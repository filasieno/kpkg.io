# kpkg

kpkg is a package manager for Kubernetes, specified as a Nix model. The package you author is a derivation: inputs, a builder, arguments, and a system parameter. The package identity is an OCI digest computed from that derivation before the build runs. Realization produces the closure, the store object, from the declared inputs. A generation record holds that closure digest plus a target, and activation makes the generation current.

CycloneDX, Flux Operator, Backstage, and Kubernetes each implement one Nix concept. CycloneDX is the closure export, written from the closure. Flux is the current candidate for the apply, and Flux Operator provisions that control plane. Backstage is the view of the store and the generations. Kubernetes is the system parameter of the derivation and the runtime that activation targets.

Activation may use cluster facts. Those facts are stored on the generation, beside the closure digest. Two clusters activating the same hash receive the same package. A difference in CRDs, APIs, or namespace is a different generation. Webhook-mutated live objects stay activation state. The package remains the realized closure.

A Helm chart enters as a fixed-output derivation. The store accepts the result only when it matches the hash declared up front. Substitution reuses a realized package by pulling its digest from a registry.

The specification is [docs/model.md](docs/model.md). The Nix research this model draws from is cited in [papers/](papers/README.md).

## API snapshot

The first API snapshot is Kubernetes 1.37, the stable minor as of 2026-12-08. The newest patch of that minor is 1.37.3, released 2026-11-25, listed on the [Kubernetes releases page](https://kubernetes.io/releases/) and tagged [v1.37.3](https://github.com/kubernetes/kubernetes/releases/tag/v1.37.3). Later minors can be hashed as further snapshots.

## Invariants

1. A package hash can be computed before any cluster exists.
2. Realization has no API-server access.
3. The same hash activates as the same closure on every cluster.
4. Cluster differences are recorded on the generation.
5. A chart enters only as a fixed-output derivation.
6. Replacing CycloneDX, Backstage, or Flux leaves every existing package hash unchanged.

## License

Apache License, Version 2.0. Copyright 2026 Fabio Filasieno. See [LICENSE](LICENSE).
