# kpkg

kpkg is a deterministic package manager for Kubernetes. A package is a pure function from hashed inputs to one content-addressed OCI artifact. The artifact digest is the package identity. The end state is to remove Helm charts. kpkg is a competitor to Helm, built as a Nix-style system.

The model is written out in [docs/model.md](docs/model.md). The Nix research it draws from is cited in [papers/](papers/README.md).

## Derivation

Inputs are content-addressed:

- source
- dependency artifacts
- a declared Kubernetes API snapshot
- declared bind facts

The output is one OCI artifact. Inside it:

- rendered Kubernetes manifests
- a CycloneDX SBOM
- a Backstage catalog entity descriptor

Same inputs, same digest.

## Pillars

**Package format.** The package format is the derivation. The digest of its OCI artifact is the identity of the package.

**CycloneDX.** CycloneDX is the bill of materials the build writes into the artifact.

**Flux.** Flux is the applier. It reconciles the artifact. Flux Operator provisions the Flux control plane by creating a FluxInstance. That control plane is what applies packages.

**Backstage.** Backstage is the catalog and the UI. It consumes the entity descriptors that packages emit. It sits outside the build graph.

## API snapshot

The first API snapshot is Kubernetes 1.37, the stable minor as of 2026-12-08. The newest patch of that minor is 1.37.3, released 2026-11-25, listed on the [Kubernetes releases page](https://kubernetes.io/releases/) and tagged [v1.37.3](https://github.com/kubernetes/kubernetes/releases/tag/v1.37.3). On that date 1.38 was still a pre-release, so 1.37 is the stable minor.

A package records the API snapshot as a hashed input. Other minors can be hashed as further inputs.

## Bind

Cluster state is not an implicit input. A separate bind step takes declared, hashed cluster facts: CRDs, available APIs, and namespace. If those facts change, the bind digest changes.

## Chart ingestion

Existing Helm charts are untrusted inputs. kpkg can ingest a chart and emit a kpkg artifact. Removing Helm is the end state. Chart ingestion is how packages get onto the system.

## Nearby work

Design context, one line each:

- **Timoni** packages Kubernetes applications as CUE modules and distributes those modules as OCI artifacts.
- **kpt** packages Kubernetes configuration as directories of resource files and automates edits to them.
- **Carvel** is a set of single-purpose tools for building, configuring, and deploying to Kubernetes, including imgpkg for OCI bundles.
- **Helm OCI** pushes and pulls Helm charts from OCI registries.
- **kubenix** manages Kubernetes resources with Nix, and **Nixidy** evaluates Nix into manifests for Argo CD.
- **Flux OCIRepository** is the Flux source that fetches an OCI artifact and records its digest for reconciliation.

## License

Apache License, Version 2.0. Copyright 2026 Fabio Filasieno. See [LICENSE](LICENSE).
