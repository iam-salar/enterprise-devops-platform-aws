# enterprise-devops-platform-aws
🚀 Cloud-native AWS DevOps &amp; Platform Engineering monorepo. Production-grade infrastructure and GitOps workflows built with EKS, Terraform, GitHub Actions, ArgoCD, Vault, and Observability tools.
# Enterprise DevOps Platform on AWS

An end-to-end, production-minded DevOps and Platform Engineering reference architecture on AWS (`eu-north-1`), built as a monorepo with Infrastructure as Code, GitOps delivery, centralized secrets management, full observability, and operational runbooks.

## Architecture Overview

Developer Push / Pull Request
              │
              ▼
    GitHub (Monorepo)
              │
              ▼
    GitHub Actions (CI)
      ├── Terraform fmt / validate / tflint / Checkov
      ├── Service build & unit tests
      ├── Container build + Trivy vulnerability scan
      └── Push to Amazon ECR (via AWS OIDC - no static IAM keys)
              │
              ▼
  GitOps Commit (Helm values)
              │
              ▼
    ArgoCD (on Amazon EKS)
      ├── Deploys reference microservices & mock datastores
      ├── Injects secrets via Vault / External Secrets Operator
      └── Exports metrics & logs (Prometheus, Grafana, Loki, Alertmanager)
