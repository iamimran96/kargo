# Kargo PoC - GitOps Progressive Delivery

This repository demonstrates a Kubernetes GitOps workflow using ArgoCD and Kargo for progressive delivery across multiple environments.

## Overview

This PoC showcases:
- Multi-environment Kubernetes deployments (dev, staging, prod)
- GitOps continuous deployment with ArgoCD
- Progressive delivery and automated promotion with Kargo
- Configuration management using Kustomize overlays

## Technology Stack

- **Kubernetes**: Container orchestration platform
- **ArgoCD**: Declarative GitOps CD tool
- **Kargo**: Progressive delivery and promotion automation (by Akuity)
- **Kustomize**: Kubernetes native configuration management
- **nginx 1.27.2**: Sample application being deployed

## Repository Structure

```
kargo-poc/
├── apps/                          # Application configurations
│   ├── base/nginx/               # Base nginx deployment
│   │   ├── deployment.yaml       # Base deployment manifest
│   │   ├── service.yaml          # Service definition
│   │   └── kustomization.yaml    # Base kustomization
│   ├── dev/nginx/                # Development environment overlay
│   │   ├── kustomization.yaml    # Dev: 1 replica, 50m CPU, 64Mi memory
│   │   └── patch.yaml            # Dev resource patches
│   ├── staging/nginx/            # Staging environment overlay
│   │   ├── kustomization.yaml    # Staging: 2 replicas, 100m CPU, 128Mi memory
│   │   └── patch.yaml            # Staging resource patches
│   └── prod/nginx/               # Production environment overlay
│       ├── kustomization.yaml    # Prod: 3 replicas, 200m CPU, 256Mi memory
│       └── patch.yaml            # Prod resource patches
├── argo-cd/                      # ArgoCD Application manifests
│   ├── dev/nginx-dev.yaml        # Dev ArgoCD application
│   ├── staging/nginx-staging.yaml # Staging ArgoCD application
│   └── prod/nginx-prod.yaml      # Production ArgoCD application
└── kargo/                        # Kargo configurations (for future use)
```

## Environment Configuration

### Development
- **Namespace**: `nginx-dev`
- **Replicas**: 1
- **Resources**: 50m CPU request, 64Mi memory
- **Image**: nginx:1.27.2
- **Kargo Stage**: `kargo-demo:dev`

### Staging
- **Namespace**: `nginx-staging`
- **Replicas**: 2
- **Resources**: 100m CPU request, 128Mi memory
- **Image**: nginx:1.27.2
- **Kargo Stage**: `kargo-demo:dev`

### Production
- **Namespace**: `nginx-prod`
- **Replicas**: 3
- **Resources**: 200m CPU request, 256Mi memory
- **Image**: nginx:1.27.2
- **Kargo Stage**: `kargo-demo:prod`

## Deployment Workflow

1. **GitOps Flow**: Changes committed to this repository trigger ArgoCD sync
2. **Automated Sync**: ArgoCD applications have auto-sync enabled with pruning and self-heal
3. **Progressive Delivery**: Kargo manages promotion across environments
4. **Image Management**: Kustomize handles image tag updates per environment

## Prerequisites

- Kubernetes cluster (target cluster: `demo1`)
- ArgoCD installed and configured
- Kargo installed and configured with stages:
  - `kargo-demo:dev`
  - `kargo-demo:prod`

## Usage

### Validate Kustomize Configurations

```bash
# Test dev environment
kubectl kustomize apps/dev/nginx

# Test staging environment
kubectl kustomize apps/staging/nginx

# Test prod environment
kubectl kustomize apps/prod/nginx
```

### Deploy ArgoCD Applications

```bash
# Deploy all environments
kubectl apply -f argo-cd/dev/nginx-dev.yaml
kubectl apply -f argo-cd/staging/nginx-staging.yaml
kubectl apply -f argo-cd/prod/nginx-prod.yaml
```

### Update Image Version

To update the nginx image version for an environment, edit the corresponding kustomization file:

```bash
# Example: Update dev environment to nginx 1.27.3
# Edit apps/dev/nginx/kustomization.yaml and change newTag to "1.27.3"
```

### Promote Changes

Kargo handles automated promotion between stages based on the configured workflow:
- Changes in dev can be promoted to staging
- Validated staging changes can be promoted to production

## ArgoCD Integration

Each ArgoCD application is configured with:
- **Auto-sync**: Enabled with prune and self-heal
- **Namespace Creation**: Automatic via `CreateNamespace=true`
- **Sync Wave**: Priority 10
- **Kargo Authorization**: Connected to Kargo stages for promotion

## Notes

- All environments currently use nginx:1.27.2 (pinned for stability)
- Resource limits scale appropriately per environment
- Each environment deploys to its own namespace
- ArgoCD apps target cluster named "demo1"

## Recent Fixes

The repository has been updated to resolve the following issues:
1. Fixed directory structure inconsistency (added nginx subdirectories to staging and prod)
2. Corrected ArgoCD application names (staging and prod were incorrectly named nginx-dev)
3. Fixed kustomize resource path references to properly point to base/nginx directory
4. All configurations now successfully validate with kubectl kustomize
