# Advanced Fabrics Core

Advanced Fabrics (AdvFab) is an observe-first, provider-neutral network evidence controller for Kubernetes. It turns Linux, Cilium, FRR, DNS, Gateway API, and declared topology facts into versioned evidence without treating missing data as healthy.

## Start here

- [Core README](https://github.com/advanced-fabrics/core#readme) — install and development
- [Component standard](https://github.com/advanced-fabrics/core/blob/main/docs/COMPONENT-STANDARD.md) — repository-enforced requirements
- [Component contract](https://github.com/advanced-fabrics/core/blob/main/docs/component-contract.md) — producer and consumer boundary
- [Dependency map](https://github.com/advanced-fabrics/core/blob/main/docs/DEPENDENCIES.md) — required and optional integrations
- [Scenario matrix](https://github.com/advanced-fabrics/core/blob/main/docs/SCENARIO-MATRIX.md) — network reality and evidence coverage
- [Measurement catalog](https://github.com/advanced-fabrics/core/blob/main/docs/osi-measurement-catalog.yaml) — symbols, units, scopes, windows, and uncertainty
- [Repository consolidation](https://github.com/advanced-fabrics/core/blob/codex/simplify-repository-surface/docs/REPOSITORY-CONSOLIDATION.md) — proposed organization simplification

## Five-minute installation

```sh
helm upgrade --install advanced-fabric \
  oci://ghcr.io/advanced-fabrics/charts/advanced-fabric \
  --version 1.0.0-rc.14 \
  --namespace advanced-fabric --create-namespace
```

Public defaults keep the runtime and guarded apply disabled. Enable observation through a reviewed values file; installation by itself never authorizes network mutation.

## What AdvFab owns

AdvFab owns versioned measurement definitions, bounded evidence collection, observation resources, and explicitly authorized guarded apply. Kubernetes, Cilium, FRR, routers, DNS providers, consumers, and telemetry stores retain their own lifecycle and authority.

Consumers use the published CRDs and advertised Observation API. They should not depend on internal ConfigMaps, release names, namespaces, or a particular UI.

## Project layout

The organization is converging on a small set of clear surfaces:

- **core** — runtime monorepo, API contracts, chart, CLI, providers, SDKs, examples, and conformance
- **headlamp-advanced-fabric** — independently released read-only UI client
- **docs** — published documentation, specifications, AFEPs, and project website
- **community** — governance, roadmap, maintainers, and public planning
- **.github** — organization-wide policies, templates, and reusable workflows

Private product requirements and licensed source assets remain separate because they have different access and licensing boundaries. Existing repositories are migrated before they are archived; repositories are not deleted.

## Evidence semantics

Unknown, stale, partial, and contradictory evidence remain distinct. Missing evidence is not zero. O/S/I values and trade-off claims require matching scope, procedure, time window, validity, and uncertainty. Descriptive association is not presented as an identified causal trade-off.

## Support and contribution

- [Contributing](https://github.com/advanced-fabrics/core/blob/main/CONTRIBUTING.md)
- [Security policy](https://github.com/advanced-fabrics/core/blob/main/SECURITY.md)
- [Issues](https://github.com/advanced-fabrics/core/issues)
- [Community governance](https://github.com/advanced-fabrics/community)

Advanced Fabrics is licensed under Apache-2.0. It is not a CNCF project and does not claim CNCF endorsement.
