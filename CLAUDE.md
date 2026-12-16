# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a Tekton CI demo repository that deploys and configures a Tekton CI system on Kubernetes using GitOps with Flux. The repository demonstrates how to bootstrap a K3d cluster with Flux and deploy Tekton pipelines, tasks, and triggers.

## Architecture

### Directory Structure

- **clusters/local/** - Flux Kustomization definitions that define what gets deployed to the cluster
  - **flux-system/** - Flux bootstrap configuration (Flux v2.6.4)
  - `tekton-base.yaml`, `tekton-ci-config.yaml`, `tekton-tasks.yaml`, `tekton-triggers.yaml` - Flux Kustomization resources that reference the corresponding directories

- **tekton-base/** - Base Tekton installation (pipeline runtime and dashboard)
  - Installs Tekton Pipelines v1.9.0 LTS and Dashboard v0.64.0 from upstream releases

- **tekton-tasks/** - Reusable Tekton tasks from the catalog
  - Imports tasks from Tekton Catalog: git-clone (v0.10), buildah (v0.9), buildpacks (v0.6)

- **tekton-ci-config/** - Custom pipelines and tasks
  - `pipeline-hello-goodbye.yaml` - Simple demo pipeline with sequential tasks
  - `pipeline-show-parameter.yaml` - Pipeline that echoes git parameters (used by triggers)
  - Custom tasks: hello, goodbye, echo-parameter, random-number-generator

- **tekton-triggers/** - Event-driven pipeline execution
  - Uses Tekton Triggers v0.34.0
  - `gitlab-trigger-pipeline-listener.yaml` - EventListener that responds to GitLab Push Hook events
  - Extracts git revision and repository URL from webhook payload
  - Automatically creates PipelineRuns when triggered

### Deployment Flow

The repository uses Flux for GitOps. The deployment hierarchy is:
1. **tekton-base** - Installed first (core Tekton components)
2. **tekton-tasks** - Installed after base (catalog tasks)
3. **tekton-triggers** - Depends on tasks
4. **tekton-ci-config** - Depends on tasks (custom pipelines using base tasks)

Flux continuously reconciles these Kustomizations every 5 minutes, applying changes from the repository.

## Common Commands

### Cluster Bootstrap

Create a K3d cluster with ingress exposure:
```bash
k3d cluster create -p "8081:80@loadbalancer" --agents 2
```

Switch to the K3d context:
```bash
kubectl config use-context k3d-k3s-default
kubectl cluster-info
```

Bootstrap Flux (requires GitHub token with `repo_status` and `public_repo` scopes):
```bash
GITHUB_TOKEN=<token> flux bootstrap github \
  --owner=<repo-owner> \
  --repository=tekton-demo \
  --private=false \
  --personal=true \
  --branch=main \
  --path=clusters/local
```

### Monitoring Deployment

Watch Flux Kustomization status:
```bash
kubectl get Kustomization -n flux-system -w
```

Wait for specific Kustomizations:
```bash
kubectl -n flux-system wait --for=condition=READY=True --timeout=60s kustomizations.kustomize.toolkit.fluxcd.io/tekton-base
kubectl -n flux-system wait --for=condition=READY=True --timeout=60s kustomizations.kustomize.toolkit.fluxcd.io/tekton-tasks
kubectl -n flux-system wait --for=condition=READY=True --timeout=60s kustomizations.kustomize.toolkit.fluxcd.io/tekton-triggers
kubectl -n flux-system wait --for=condition=READY=True --timeout=60s kustomizations.kustomize.toolkit.fluxcd.io/tekton-ci-config
```

### Tekton CLI Operations

List deployed tasks and pipelines:
```bash
tkn task list
tkn pipeline list
```

Create a manual pipeline run:
```bash
kubectl create -n tekton-pipelines -f hello-goodbye-pipeline-run.yaml
```

Get pipeline run logs:
```bash
tkn pr logs <pipeline-run-name> -n tekton-pipelines
```

Wait for pipeline completion:
```bash
kubectl -n tekton-pipelines wait --for=condition=SUCCEEDED=True --timeout=60s pipelineruns.tekton.dev/<pipeline-run-name>
```

### Accessing Tekton Dashboard

Port-forward to the dashboard:
```bash
kubectl --namespace tekton-pipelines port-forward svc/tekton-dashboard 9097:9097
```

Then access at http://localhost:9097

### Testing Triggers

Trigger a pipeline via webhook (simulates GitLab push event):
```bash
./trigger-tekton.sh
```

This sends a POST request to `http://localhost:8081` with the GitLab webhook payload from `gitlab-push-event.json`. The EventListener creates a PipelineRun with parameters extracted from the webhook.

Find triggered pipeline runs by event ID:
```bash
kubectl get pipelineruns -n tekton-pipelines -l triggers.tekton.dev/triggers-eventid==<event-id>
```

## Validation

The repository uses GitHub Actions for CI (`.github/workflows/create-cluster.yml`). On every push, it:
1. Creates a K3d cluster (K3d v5.8.3)
2. Bootstraps Flux (Flux CLI v2.7.5)
3. Waits for all Kustomizations to be ready
4. Executes a test pipeline run
5. Triggers and verifies webhook-based pipeline execution

This ensures all Tekton configurations are valid and deployable.

## Component Versions

This repository uses the following pinned versions (last updated: February 2025):

### Tekton Components
- **Tekton Pipelines**: v1.9.0 LTS (released Jan 2025)
- **Tekton Dashboard**: v0.64.0 (released Dec 2025)
- **Tekton Triggers**: v0.34.0 (released Nov 2024)
- **Tekton CLI (tkn)**: v0.43.0 (released Nov 2025)

### Catalog Tasks
- **git-clone**: v0.10
- **buildah**: v0.9
- **buildpacks**: v0.6

### Infrastructure
- **Flux CD**: v2.6.4 (components) / v2.7.5 (CLI)
- **K3d**: v5.8.3

### CI/CD
- **GitHub Actions**: actions/checkout@v6
- All tool versions are explicitly pinned in `.github/workflows/create-cluster.yml` for reproducible builds
