# Package model

The Nix model is the specification of kpkg. The package manager is the derivation model, and this document specifies that model before the substrate that implements it. CycloneDX, Flux Operator, Backstage, and Kubernetes are the substrate. Each one implements exactly one Nix concept.

Citations for the Nix work this model draws from are in [papers/README.md](../papers/README.md).

## Concepts

Every technology choice is assigned to exactly one Nix concept.

| Nix concept | kpkg concept | Implement it with |
| --- | --- | --- |
| Derivation | The package you author. Inputs, builder, arguments, and a system parameter. | A small derivation format kpkg designs. This is the product. |
| Output path | The package identity, known from the inputs before the build runs. | An OCI digest computed from the derivation (input-addressed). |
| Realization | The sandboxed build. It sees only declared inputs and emits manifests. | A builder with no API-server credentials. A CI job or a later controller both qualify. |
| Closure | The output plus every transitive dependency. | The store object. |
| Closure export | A projection of that closure for other tools. | CycloneDX, written from the closure. |
| Fixed-output derivation | An impure producer admitted only when the output hash matches a hash declared up front. | Helm chart ingestion. |
| Substitution | Reuse a realized package when the digest already exists. | Registry pull by digest. |
| Generation | The pointer a cluster runs. Rollback moves the pointer. | A generation record: closure digest plus target. |
| Activation | The effectful step that makes a generation current. | An operator. Flux is the current candidate for the apply. Flux Operator provisions that control plane. |
| Query | A view of the store and the generations. | Backstage. |

## Derivation and output path

The derivation is the package you author. It names its inputs, its builder, its arguments, and a system parameter. kpkg designs a small derivation format for that package. The format is the product.

The output path is the package identity. It is an OCI digest computed from the derivation. The identity is known from the inputs before the build runs. The digest is input-addressed.

## Realization, closure, and substitution

Realization is the sandboxed build. The builder sees the declared inputs and emits manifests. The builder has no API-server credentials. A CI job qualifies as that builder. A later controller qualifies as that builder.

Realization produces the closure: the output plus every transitive dependency. The closure is the store object.

Closure export is a projection of that closure for other tools. CycloneDX is written from the closure.

Substitution reuses a realized package when the digest already exists, by pulling that digest from a registry.

## Generation and activation

A generation is the pointer a cluster runs. The generation record holds the closure digest and the target. Rollback moves the pointer.

Activation is the effectful step that makes a generation current. An operator performs it. Flux is the current candidate for the apply. Flux Operator provisions that control plane.

Realization produces the closure and has no API-server access. Activation may use cluster facts. Those facts are stored on the generation, beside an unchanged closure digest. Two clusters activating the same hash receive the same package. A difference in CRDs, APIs, or namespace is a different generation. Webhook-mutated live objects stay activation state. The package remains the realized closure.

## Chart ingestion

Chart ingestion is a fixed-output derivation. The chart build may be impure. The store accepts the result only when it matches the hash declared up front.

## One mechanism per concept

A mechanism is accepted when it implements one row of the table above.

Flux Operator implements activation and control-plane provisioning. CycloneDX implements closure export. Backstage implements query. Kubernetes is the system parameter of the derivation, hashed as an API snapshot, and the runtime that activation targets.

## API snapshot

The first API snapshot is Kubernetes 1.37, the stable minor as of 2026-12-08. The newest patch of that minor is 1.37.3, released 2026-11-25, listed on the [Kubernetes releases page](https://kubernetes.io/releases/) and tagged [v1.37.3](https://github.com/kubernetes/kubernetes/releases/tag/v1.37.3). On that date 1.38 was still a pre-release, so 1.37 is the stable minor. Later minors can be hashed as further API snapshots.

## Invariants

1. A package hash can be computed before any cluster exists.
2. Realization has no API-server access.
3. The same hash activates as the same closure on every cluster.
4. Cluster differences are recorded on the generation.
5. A chart enters only as a fixed-output derivation.
6. Replacing CycloneDX, Backstage, or Flux leaves every existing package hash unchanged.

## Neighboring work

Design context, one line each:

- **Timoni** packages Kubernetes applications as CUE modules and distributes those modules as OCI artifacts.
- **kpt** packages Kubernetes configuration as directories of resource files and automates edits to them.
- **Carvel** is a set of single-purpose tools for building, configuring, and deploying to Kubernetes, including imgpkg for OCI bundles.
- **Helm OCI** pushes and pulls Helm charts from OCI registries.
- **kubenix** manages Kubernetes resources with Nix, and **Nixidy** evaluates Nix into manifests for Argo CD.
- **Flux OCIRepository** is the Flux source that fetches an OCI artifact and records its digest for reconciliation.
