
# Naming, Branching, and Commit Conventions

This document defines the repository-wide standards for naming resources, managing branches, writing commits, and tagging releases in **Enterprise DevOps Platform on AWS**.

## 1. Environments

- `lab`: Cost-optimized reference environment deployed in `eu-north-1` (Stockholm) for iterative validation and demos.
- `prod`: Production-like multi-AZ reference configuration (documented and validated via IaC; torn down after demos to control AWS spend).
- `shared`: Cross-environment or bootstrap resources (such as remote state backend or shared tooling definitions).

## 2. Resource Naming Convention

Use lowercase kebab-case with a consistent project prefix:


<project>-<env>-<component>-<purpose>
