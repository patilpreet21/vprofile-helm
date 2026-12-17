
# VProfile Helm – Kubernetes Deployment & GitOps

![Helm](https://img.shields.io/badge/Helm-3.0+-0F1689?logo=helm&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-EKS-326CE5?logo=kubernetes&logoColor=white)
![GitOps](https://img.shields.io/badge/Delivery-GitOps-2E7D32)

## Overview

This repository contains the Helm-based deployment configuration and Argo CD GitOps configuration for the VProfile application running on Amazon Elastic Kubernetes Service (Amazon EKS).

It is part of a multi-repository DevOps implementation in which application CI, Kubernetes deployment configuration, and cloud infrastructure are maintained separately.

Helm provides reusable Kubernetes deployment packaging, while Argo CD uses the Git repository as the source of truth for application delivery.

## Project Objectives

- Package Kubernetes resources using Helm charts.
- Maintain application code and deployment configuration in separate repositories.
- Implement Git-based deployment management.
- Automate application image updates through CI/CD.
- Implement GitOps-based continuous delivery using Argo CD.
- Deploy and manage containerized applications on Amazon EKS.

## Architecture & Deployment Workflow

```text
              APPLICATION CI
        ┌──────────────────────────┐
        │       vprofile-app       │
        │                          │
        │  Developer Push / PR     │
        │          │               │
        │          ▼               │
        │  Build & Test            │
        │  SonarQube Analysis      │
        │          │               │
        │          ▼               │
        │  Docker Image Build      │
        │          │               │
        │          ▼               │
        │  Push Image to Amazon ECR│
        └────────────┬─────────────┘
                     │
                     ▼
        ┌──────────────────────────┐
        │      vprofile-helm       │
        │                          │
        │  Helm Chart              │
        │  Argo CD Configuration   │
        │                          │
        │  Image Tag Update        │
        └────────────┬─────────────┘
                     │
                     ▼
        ┌──────────────────────────┐
        │         Argo CD          │
        │                          │
        │  GitOps Reconciliation   │
        │  Desired State Sync      │
        └────────────┬─────────────┘
                     │
                     ▼
        ┌──────────────────────────┐
        │       Amazon EKS         │
        │                          │
        │  Kubernetes Workloads    │
        │  Helm-based Deployment   │
        └──────────────────────────┘

        Infrastructure provisioned
        separately using Terraform
```

## End-to-End Workflow

1. Developers make application changes in the `vprofile-app` repository and raise pull requests.
2. GitHub Actions triggers the CI pipeline to perform application build, testing and code-quality checks.
3. After successful validation and merging into the main branch, the pipeline builds a Docker image.
4. The Docker image is pushed to Amazon Elastic Container Registry (ECR).
5. The CI workflow updates the application image reference/tag in the `vprofile-helm` repository.
6. Argo CD monitors the configured Git repository and detects changes in the desired deployment configuration.
7. Argo CD reconciles the desired state with the Amazon EKS cluster.
8. Kubernetes deploys the updated application using the Helm chart.

## Repository Structure

```text
vprofile-helm/
│
├── argocd/
│   └── Argo CD Application Configuration
│
└── vprofile/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        └── Kubernetes Resource Templates
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Helm | Kubernetes application packaging |
| Kubernetes | Container orchestration |
| Amazon EKS | Managed Kubernetes cluster |
| Argo CD | GitOps-based continuous delivery |
| Amazon ECR | Docker image registry |
| GitHub | Source code and version control |
| GitHub Actions | CI/CD automation |
| Terraform | AWS infrastructure provisioning |

## Helm Chart Management

### 1. Clone Repository

```bash
git clone https://github.com/patilpreet21/vprofile-helm.git

cd vprofile-helm
```

### 2. Validate Helm Chart

```bash
helm lint ./vprofile
```

### 3. Generate Kubernetes Manifests

```bash
helm template vprofile ./vprofile
```

### 4. Install or Upgrade Helm Release

For manual testing or troubleshooting:

```bash
helm upgrade --install vprofile ./vprofile \
  --namespace vprofile \
  --create-namespace
```

In the GitOps workflow, Argo CD manages the deployment.

### 5. Verify Deployment

```bash
kubectl get pods -n vprofile

kubectl get services -n vprofile

kubectl get deployments -n vprofile

kubectl get applications -n argocd
```

## Related Project Repositories

This project is part of a complete AWS DevOps implementation.

| Repository | Description |
|---|---|
| [vprofile-app](https://github.com/patilpreet21/vprofile-app) | Application source code and CI/CD pipeline |
| [vprofile-helm](https://github.com/patilpreet21/vprofile-helm) | Helm charts and Argo CD GitOps configuration |
| [vprofile-infra](https://github.com/patilpreet21/vprofile-infra) | AWS infrastructure provisioning using Terraform |

## Key DevOps Concepts Demonstrated

- **CI/CD Automation:** Automated application build, testing and Docker image publishing.
- **Helm Package Management:** Reusable and configurable Kubernetes deployment templates.
- **GitOps:** Git-based desired-state management using Argo CD.
- **Continuous Delivery:** Automated synchronization of application configuration with Amazon EKS.
- **Containerization:** Docker image build and publishing to Amazon ECR.
- **Infrastructure as Code:** AWS infrastructure managed independently using Terraform.
- **Version Control:** Git-based change tracking and deployment configuration management.

## Author

**Preet Patil**

AWS DevOps Engineer | Kubernetes | CI/CD | Terraform | GitOps

**GitHub:** [patilpreet21](https://github.com/patilpreet21) | **LinkedIn:** [Preet Patil](https://www.linkedin.com/in/preet-patil/)

---

This project demonstrates an end-to-end DevOps workflow integrating CI/CD, containerization, Helm, Kubernetes, Argo CD and AWS EKS.
