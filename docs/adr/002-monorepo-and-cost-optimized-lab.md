# ADR-002: Monorepo and Cost-Optimized Lab Strategy

- **Status:** Accepted
- **Date:** 2026-12-21

## Context

Managing infrastructure modules, Helm charts, ArgoCD manifests, ADRs, and reference services across separate repositories increases version-skew and review overhead for a portfolio platform. Running full multi-AZ production sizing continuously on AWS is also cost-prohibitive for iterative lab work.

## Decision

Adopt a **single monorepo** with path-scoped CI triggers and `CODEOWNERS`, target **`eu-north-1` (Europe - Stockholm)** for AWS deployments, and separate `terraform/envs/lab` (single NAT gateway where applicable, Spot/small nodes, teardown after verification) from `terraform/envs/prod` (multi-AZ reference configuration).

## Consequences

- **Pros:** Atomic cross-layer changes, unified documentation, predictable low lab spend with AWS Budget alerts.
- **Cons:** Requires strict path filtering and discipline so unrelated changes do not trigger unnecessary pipelines.
