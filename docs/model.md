# Package model

A kpkg package is a pure function from content-addressed inputs to one OCI artifact. The digest of that artifact is the package identity. This document describes the derivation, the artifact layout, the bind step, and how Flux consumes the artifact.

## Derivation

The derivation has four inputs. Each one is named by a hash, so the function cannot see a moving target behind the name.

| Input | What is hashed |
| --- | --- |
| Source | The package source, or a Helm chart presented as an untrusted source input. |
| Dependency artifacts | The OCI digests of packages this package builds on. |
| Kubernetes API snapshot | A declared snapshot of the Kubernetes API. The first snapshot kpkg targets is Kubernetes 1.37. |
| Bind facts | A declared document of CRDs, available APIs, and namespace. |

The function yields one OCI artifact. Evaluated again on the same four inputs, it yields the same digest.

The API snapshot is an input, so a later Kubernetes minor is another hashed snapshot. The first target is 1.37 because that was the stable minor on 2026-12-08 (newest patch 1.37.3, released 2026-11-25; see the [Kubernetes releases page](https://kubernetes.io/releases/)).

Chart ingestion uses the source slot. A Helm chart is hashed and passed in as an untrusted input. The derivation emits a kpkg artifact. The chart does not remain the package format. The README covers that migration path.

## OCI artifact layout

The artifact is one OCI object. Its manifest digest is the package identity. The payload has three parts and nothing else is required for the package to be complete:

```text
manifests/           rendered Kubernetes objects
sbom.cdx.json        CycloneDX bill of materials
catalog-info.yaml    Backstage catalog entity descriptor
```

`manifests/` holds the objects to apply, already rendered for the API snapshot and the bind facts that went into the derivation.

`sbom.cdx.json` is a CycloneDX SBOM for that build. CycloneDX is an output. The bill of materials records what the derivation consumed. It is cargo in the artifact.

`catalog-info.yaml` is a Backstage catalog entity descriptor emitted by the package. Backstage loads entities from artifacts after the build. Backstage is the catalog and the UI. It is outside the build graph, and it does not apply objects.

## Bind

Cluster state is not an implicit input. The derivation does not query the apiserver, and it does not read CRDs, discovery, or the target namespace from a live cluster.

Bind is a separate step that builds the facts input:

- the CRDs the package is allowed to assume
- the API groups and versions that are available
- the namespace the objects are rendered for

That declaration is hashed. The hash is the bind-facts input above. The derivation then runs, and the digest of the resulting artifact is the bind digest. Change the declared CRDs, APIs, or namespace, and the facts hash changes, so the bind digest changes.

Two clusters that declare the same facts produce the same bind digest. Two clusters that declare different facts produce different bind digests. Drift between a declaration and a live cluster is a property of the declaration. It is not a hidden build input.

## How Flux consumes the artifact

Flux is the applier. It reconciles the OCI artifact whose digest is the bind digest.

Flux OCIRepository is the source that fetches that artifact from a registry and records the digest it resolved. Flux's existing apply path then reconciles the manifests in the artifact. kpkg publishes the artifact. It does not add an apply controller of its own.

Flux Operator's role is to provision this control plane. It does that by creating a FluxInstance. The operator is how the Flux controllers come to exist. The package model stays the derivation, and the object Flux reconciles stays the artifact.
