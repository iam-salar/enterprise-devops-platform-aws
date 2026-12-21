
# ADR-001: GitHub Actions over Jenkins for CI

- **Status:** Accepted
- **Date:** 2026-12-21

## Context

The platform requires automated validation for Terraform modules, linting, unit tests, container builds, vulnerability scanning, and registry pushes. Both GitHub Actions and Jenkins were evaluated.

## Decision

Use **GitHub Actions** as the primary CI platform, authenticating to AWS via **OIDC** rather than long-lived static credentials.

## Consequences

- **Pros:** Zero always-on control-plane maintenance cost for the lab, native GitHub PR checks, first-class OIDC federation with AWS IAM, reusable workflows.
- **Cons:** Self-hosted runners may still be required for private network access or heavy stateful workloads; organizations with legacy Jenkins shared libraries face migration effort.
