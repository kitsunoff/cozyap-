# ADR-0026: Phase 1 — A Simplified, Modular Resource Model

## Status

Accepted, 2026-12-11; proposed 2026-12-08. Defines the scope of the first
implementation phase. Amended by the findings of the implementation; see
"Amendment: implementation findings".

It does not retire ADR-0021…0025. It narrows them for phase 1 and replaces the
parts that phase 1 builds differently; the table in "Relationship to other
ADRs" says which is which.

## Context

ADR-0021 designed a single orchestrator: a `Blueprint` graph of node types,
reconciled by `blueprint-controller`, with `Workload` as the only node type
owning a controller. It is coherent, but every capability in it reaches the
user only through a blueprint.

Phase 1 takes the opposite direction on one axis and keeps the rest:

- **Simpler** — each capability is a standalone kind that is useful on its own
  and can be created by hand: a cluster, a build, a deployment, an access
  request.
- **Modular** — composition is a separate, general layer on top: a template
  lists resources of any kind and wires their fields to each other with CEL.
  The template layer knows nothing about builds or workloads.

The goal is a working vertical slice — source to running application in a
target cluster — built from small parts, before any of the open questions of
ADR-0021…0025 are answered.

## Decision

### 1. API group and implementation style

All kinds are in `cozyap.io/v1alpha1`. One group is enough for phase 1;
splitting by domain is deferred until there is a reason.

The platform is **CRDs plus controller-runtime controllers**, not a dedicated
aggregated API server:

- storage, watch, RBAC, `kubectl`, and GitOps tooling come with CRDs; an
  aggregated server needs its own storage, backups and HA;
- `cozystack-ui` talks to the Kubernetes API directly and reads CRDs as-is;
- a failing `APIService` degrades discovery for every client of the cluster
  (ADR-0025 §4), which is not an acceptable risk for the platform core;
- an aggregated server means writing storage, strategy, validation and watch
  for the same functionality.

Where CRDs fall short, the gap is closed inside the same model:

| Gap | Answer |
| --- | --- |
| `TemplateInstance.spec.parameters` has a schema known only at runtime, from the `Template` | validating admission webhook |
| `InstanceRevision` can exceed the ~1.5 MB etcd object limit | compression; large revisions stored externally and referenced |
| An environment owner must see access requests living in other namespaces | mirrored into `Environment.status.accessRequests` |

An aggregated API server remains the right tool for **virtual, read-only
resources** computed on read: logs (ADR-0025) and possibly the `Application`
aggregate later. Neither is on the phase 1 critical path. `Application` is
designed so its aggregate can move to a virtual resource without an API break.

### 2. Kinds

| Kind | Scope | Created by | Purpose |
| --- | --- | --- | --- |
| `Environment` | namespace | user | A Kubernetes cluster ready for the platform, plus the components installed into it |
| `EnvironmentAccessRequest` | requester's namespace | user | "I want to deploy into environment X" |
| `EnvironmentAccessGrant` | owner's namespace | environment owner | Approval of a request |
| `ImageBuild` | namespace | user or template | Git repository + branch + Dockerfile → image in a registry |
| `Workload` | namespace | user or template | An application component deployed into an environment |
| `Application` | namespace | user or template | Metadata, and the aggregate of every resource annotated as part of it |
| `Template` | cluster | package | Parameter schema plus a list of resources wired by CEL |
| `TemplateInstance` | namespace | user | Parameters in; rendered, applied resources out |
| `InstanceRevision` | namespace | controller | An immutable rendered set of resources of one instance |

Phase conventions for every kind: `status.conditions` is the source of truth;
`status.phase` is derived from the conditions and exists for display only.

### 3. `Environment`

An `Environment` is a Cozystack `Kubernetes` application with the parameters it
has today, plus `spec.components`: the platform components the cluster needs
(an ingress controller, cert-manager, Knative, …). Components are installed by
`cozystack-operator`. The environment owner is responsible for them.

```text
Pending → Provisioning → InstallingComponents → Ready ⇄ Degraded
                                                  ↓
                                              Deleting
conditions: ClusterReady, ComponentsReady, DeletionBlocked
```

**Deletion is protected, in the manner of `kubernetes.io/pvc-protection`.** A
finalizer holds the `Environment` while any `Workload` — the owner's or anyone
else's — targets it, or any `EnvironmentAccessGrant` for it exists. The
`DeletionBlocked` condition lists what holds it. To delete, the owner revokes
the grants first; that is an explicit act. The annotation
`cozyap.io/force-delete: "true"` revokes every grant and cascades, for
administrators.

Reason: deleting a cluster must not silently destroy running applications of
somebody else. The environment owner and the application owner are different
people, and the second must learn of it from the platform.

### 4. Environment access

A requester cannot write into the owner's namespace and the owner cannot write
into the requester's, so access is two objects, matched by the controller —
the pattern of Gateway API's `ReferenceGrant`.

- `EnvironmentAccessRequest` lives in the requester's namespace and names the
  target `Environment`.
- `EnvironmentAccessGrant` lives in the owner's namespace and names the
  request. Only the environment owner approves.

```text
EnvironmentAccessRequest:
  Pending → Granted → Revoked
     ↓
   Denied
```

A grant yields a **namespace in the target cluster and a kubeconfig scoped to
it**, written to a Secret in the requester's namespace — never the cluster's
admin kubeconfig. `Workload` deploys through that kubeconfig.

Phase 1 permits access within one tenant only. Cross-tenant access is decision
register O8 and stays open.

### 5. `ImageBuild`

Git URL, branch, Dockerfile path → BuildKit → registry. The result is the image
by digest in `status.image`.

```text
Pending → Resolving (branch → commit) → Building → Succeeded
                                           ↓
                                         Failed
Succeeded → Resolving  on a new commit in the branch (polling in phase 1)
status: commit, image (by digest), lastBuild
```

Only the last build is kept in status. Build history is not an object: rollback
needs image digests, and those are recorded by `InstanceRevision` (§9).

BuildKit is chosen over Kaniko: faster, with a layer cache and rootless mode,
and Kaniko is barely maintained. **A Dockerfile build does not satisfy
requirement R1** ("without writing build scripts"); buildpacks are a later
phase, and the customer must be told so.

### 6. `Workload`

A `Workload` is rendered with the Nixys universal chart, to be forked, and
applied into the target environment through a Flux `HelmRelease` carrying the
access kubeconfig (§4).

`spec.requires` lists components the workload needs in the target cluster. The
`Workload` **only checks** them; it never installs anything. A missing or
unready component puts the workload into `Blocked` with a message naming it;
installing it is the environment owner's decision (§3). Data planes therefore
carry only what their owners chose to install (constraint V6).

```text
Pending → Blocked → Deploying → Ready ⇄ Degraded
                        ↓
                      Failed
Deleting
conditions: AccessGranted, ComponentsReady, Released, Available
```

`Blocked` reasons include `AccessMissing`, `AccessRevoked` and
`ComponentMissing`. When a grant is revoked, the workload's `HelmRelease` is
removed from the target namespace and the workload shows `AccessRevoked`.

### 7. `Application`

Metadata only. Every resource in the namespace annotated
`cozyap.io/application: <name>` is a member of the application. The
controller computes the member list and an aggregate health:

```text
status: members[], health: Healthy | Progressing | Degraded | Unknown
```

`Application` has no phase and owns nothing. This is the view-only model that
ADR-0023 rejected as an access-control boundary; phase 1 uses it only for
display and must not present it as isolation.

### 8. `Template` and `TemplateInstance`

The composition layer, with an engine of our own. kro is not adopted.

A `Template` holds an OpenAPI parameter schema and a list of resources. Each
resource has an `id` and a manifest whose fields are literals or CEL
expressions:

- **a field consisting of one expression** takes the expression's value with
  its native type — object, list or scalar — and replaces the whole subtree:
  `env: ${db.status.binding}`;
- **interpolation inside a string** always yields a string:
  `host: "${schema.name}-${schema.env}.example.com"`.

Expressions read `schema.*` (the instance parameters) and `<id>.*` (the
observed state of another resource of the same instance). A reference to
another resource is a dependency edge; the order of application is the
topological sort of those edges and is never declared. Values are re-evaluated
continuously, so a change upstream propagates downstream.

Phase 1 engine scope:

- CEL via `cel-go` with the Kubernetes CEL libraries from `k8s.io/apiserver`;
  results checked at runtime (`dyn`), static type checking against target
  schemas deferred;
- functions `omit()` — leave the field unset rather than null — and `merge()`
  for objects;
- modifiers `includeWhen` and `readyWhen`;
- server-side apply under a field manager of the instance; prune of resources
  that left the template or were excluded;
- out of scope: `forEach`, nested templates, patching resources the instance
  does not own, dynamic GVKs.

```text
Template:
  Accepted | Invalid  (expression does not compile, cycle, invalid schema)

TemplateInstance:
  Pending → Rendering → AwaitingApproval → Applying → Ready ⇄ Degraded
               ↓                             ↓
            Invalid                DataPending / Failed
  Pinned   — a revision is pinned; the live render is set aside
  Deleting — prune in reverse topological order
```

`AwaitingApproval` is entered only under manual approval (§9).

### 9. `InstanceRevision` — snapshots, rollback, approval

Each render whose result differs from the active revision produces an
`InstanceRevision`: an immutable snapshot of the rendered manifests of every
resource of the instance, with all expressions already resolved. It is
therefore a static set of resources; image digests are in it.

```text
Pending → Approved → Active → Superseded
   ↓                   ↑          │
Rejected               └──────────┘  rollback (pin)
```

- **Rollback** pins the instance to a superseded revision. While pinned, the
  live render is not applied; without the pin, live expressions would
  immediately overwrite the rollback. Unpinning resumes live wiring.
- **Manual approval** — annotation `cozyap.io/approval: manual` on the
  instance. A new revision stays `Pending` until approved, and the active one
  remains applied. Because the revision is the whole rendered result, this
  gates every change, including a new image arriving from an `ImageBuild`, not
  only a template change.
- `revisionHistoryLimit` bounds history.

Constraints:

- Secret values are not stored in revisions; Secret resources are recorded by
  reference.
- Data is not rolled back: a rollback restores the database resource, not its
  contents. The UI must say so.
- `ImageBuild` resources are excluded from rollback, so a rollback does not
  trigger a rebuild; workloads carry images by digest.
- A rollback works only while the registry still holds the old digests.
  Registry retention and `revisionHistoryLimit` must be set together (gap G3).

## Consequences

### Positive

- Every capability is usable without the template layer, and testable alone.
- The template engine is general: a new kind is composable without changes to
  it.
- Rollback and manual approval rest on one mechanism.
- No storage, HA or discovery risk of our own: everything is a CRD.

### Negative

- R1 is not met by Dockerfile builds.
- Our own CEL engine is ours to maintain: dependency inference, apply, prune and
  dynamic watches over arbitrary kinds.
- `Application` gives no isolation, and service-to-service access (ADR-0023) is
  not in phase 1.
- Parameter validation depends on a webhook being available.

## Open questions

1. Can `cozystack-operator` install packages into a tenant cluster, or do
   components go through a `HelmRelease` with `kubeConfig`?
2. Cross-tenant environment access (O8).
3. Where consumption accounting attaches (O7, R7) — still unanswered and still
   not retrofittable.
4. Commit tracking for `ImageBuild`: polling interval, and whether webhooks
   come in phase 1.

## Relationship to other ADRs

| ADR | In phase 1 |
| --- | --- |
| ADR-0021 | `Blueprint` / `BlueprintInstance` replaced by `Template` / `TemplateInstance`; graph derived from CEL references kept; `NodeType` and `BindingProfile` not built; `WorkloadRevision` replaced by `InstanceRevision` |
| ADR-0022 | Flux for apply kept; Argo Workflows and Argo Events not in phase 1; kpack replaced by BuildKit for now |
| ADR-0023 | Not in phase 1: no namespace boundary, no endpoints and dependencies |
| ADR-0024 | Unchanged |
| ADR-0025 | Unchanged; the logs subresource is the first candidate for a virtual resource |

## Amendment: implementation findings

2026-12-11. Phase 1 is implemented and verified end to end on Cozystack v1.8.
Where the implementation departs from the decision above, this section
prevails.

### Builds use Kaniko, not BuildKit (§5)

Rootless BuildKit does not run on Cozystack. Tenant namespaces enforce the
baseline Pod Security Standard, which forbids the unconfined seccomp and
AppArmor profiles BuildKit asks for, and Talos disables user namespaces, without
which rootlesskit fails even under the runtime default profile. Kaniko needs
neither and is the default builder. BuildKit stays available behind a flag for
clusters that allow it.

The concern stated in §5 still holds: Kaniko is barely maintained. Phase 2
either moves to buildpacks, which R1 needs anyway, or runs BuildKit in a place
that permits it. A Dockerfile build still does not satisfy R1.

### Components are addons of the `Kubernetes` application (§3, open question 1)

Answer to open question 1: neither of the two options. Cozystack v1.8 models
the platform components of a tenant cluster as addons of its `Kubernetes`
application (`certManager`, `ingressNginx`, …); `spec.components` enables them
in `spec.addons` and reads their state from the addon HelmReleases. Component
names are therefore Cozystack addon names. A component Cozystack has no addon
for is out of reach in phase 1.

Two further facts of the `Kubernetes` application shape `Environment`:

- worker nodes are separate `KubernetesNodes` applications, one per node group,
  which `Environment` creates and prunes; a node group runs the cluster
  Kubernetes version unless it sets its own;
- the application reports Ready once its release is installed; the cluster is
  ready only when its workloads are ready as well.

### Tenancy follows the Cozystack tenant hierarchy (§4)

Cozystack labels a tenant namespace with every tenant above it rather than with
one tenant label. "Within one tenant" therefore means within one top-level
tenant: a child tenant may be granted access to an environment of its parent.
Cross-tenant access (O8) remains open.

### The universal chart is forked and published privately (§6)

The Nixys universal chart is forked as `nxs-universal-chart` with a small
patch set: the workload image is the default image of its containers, a single
deployment runs it when the values declare none, and images pinned by digest
are rendered without a tag. The fork and every platform artifact (controller
image, Helm chart, package repository) are published to a private OCI registry,
so a cluster installs the platform with pull credentials.

### Commit tracking polls (open question 4)

`ImageBuild` polls its branch, every five minutes by default
(`spec.pollInterval`). Git webhooks are not in phase 1.
