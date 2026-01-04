# ProEngineOps - Real Estate Platform Tenant

## Overview

ProEngineOps is a modern real estate listing platform deployed as a multi-tenant application on Kubernetes using FluxCD GitOps.

## Application Components

- Frontend: React-based property listing interface
- API: Node.js/Express backend for property management
- Database: PostgreSQL for property data storage
- Cache: Redis for session and search caching

## Repository Structure

```
projects/
├── base/prophub/
│   ├── namespace.yaml              # Namespace and RBAC
│   ├── resource-quota.yaml         # Resource limits
│   ├── gitrepository.yaml          # Git source
│   ├── kustomization-deploy.yaml   # Deployment config
│   └── kustomization.yaml          # Base kustomization
├── staging/
│   ├── kustomization.yaml          # Staging overlay
│   └── prophub-staging-patch.yaml  # Staging patches
└── production/
    ├── kustomization.yaml          # Production overlay
    └── prophub-production-patch.yaml # Production patches
```

## Deployment Repository

The actual Kubernetes manifests are maintained in a separate repository:
https://github.com/Oghenesuvwe-dev/proengineops-deploy

Expected structure:
```
proengineops-deploy/
├── k8s/
│   ├── base/
│   │   ├── frontend-deployment.yaml
│   │   ├── api-deployment.yaml
│   │   ├── postgres-statefulset.yaml
│   │   ├── redis-deployment.yaml
│   │   └── services.yaml
│   ├── staging/
│   │   └── kustomization.yaml
│   └── production/
│       └── kustomization.yaml
└── README.md
```

## Resource Allocation

### Staging
- CPU: 4 cores (request), 8 cores (limit)
- Memory: 8Gi (request), 16Gi (limit)
- Pods: 30 max
- Sync interval: 1 minute

### Production
- CPU: 4 cores (request), 8 cores (limit)
- Memory: 8Gi (request), 16Gi (limit)
- Pods: 30 max
- Sync interval: 10 minutes

## Deployment Flow

1. Developer pushes changes to proengineops-deploy repository
2. FluxCD detects changes (1min staging, 10min production)
3. Flux applies manifests to prophub namespace
4. Health checks verify frontend and API deployments
5. Application is live

## Access

Staging: https://staging.prophub.example.com
Production: https://prophub.example.com

## Monitoring

```bash
# Check deployment status
flux get kustomizations -n prophub

# View logs
kubectl logs -n prophub -l app=prophub-frontend
kubectl logs -n prophub -l app=prophub-api

# Check resources
kubectl get all -n prophub
kubectl top pods -n prophub
```

## Rollback

```bash
# Suspend reconciliation
flux suspend kustomization proengineops-deploy -n prophub

# Revert Git commit
cd proengineops-deploy
git revert <commit-hash>
git push

# Resume reconciliation
flux resume kustomization proengineops-deploy -n prophub
```

## Features

- Property listings with search and filters
- User authentication and profiles
- Property image galleries
- Booking and inquiry system
- Admin dashboard for property management
- Real-time notifications
- Map integration for property locations

## Tech Stack

- Frontend: React, TypeScript, Tailwind CSS
- Backend: Node.js, Express, TypeScript
- Database: PostgreSQL 15
- Cache: Redis 7
- Storage: S3-compatible object storage
- Search: Elasticsearch (optional)
