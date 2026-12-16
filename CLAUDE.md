# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a Tekton CI demo repository that deploys and configures a Tekton CI system on Kubernetes using GitOps with Flux. The repository demonstrates how to bootstrap a K3d cluster with Flux and deploy Tekton pipelines, tasks, and triggers.

## Architecture

### Directory Structure

- **clusters/local/** - Flux Kustomization definitions that define what gets deployed to the cluster
  - **flux-system/** - Flux bootstrap configuration (Flux v2.10.2)
  - `tekton-base.yaml`, `tekton-ci-config.yaml`, `tekton-tasks.yaml`, `tekton-triggers.yaml` - Flux Kustomization resources that reference the corresponding directories

- **tekton-base/** - Base Tekton installation (pipeline runtime and dashboard)
  - Installs Tekton Pipelines v1.19.0 and Dashboard v0.75.0 from upstream releases

- **tekton-tasks/** - Reusable Tekton tasks from the catalog
  - Imports tasks from Tekton Catalog: git-clone (v0.10), buildah (v0.9), buildpacks (v0.6)

- **tekton-ci-config/** - Custom pipelines and tasks
  - `pipeline-hello-goodbye.yaml` - Simple demo pipeline with sequential tasks
  - `pipeline-show-parameter.yaml` - Pipeline that echoes git parameters (used by triggers)
  - Custom tasks: hello, goodbye, echo-parameter, random-number-generator

- **tekton-triggers/** - Event-driven pipeline execution
  - Uses Tekton Triggers v0.37.5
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
  --repository=tekton-pipeline-and-task-test \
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

The primary CI workflow is `.github/workflows/e2e-test.yml`. It runs on every push to `main` and on manual dispatch, needs no repository secrets, and never writes back to the repo. On each run it:
1. Creates a K3d cluster (K3d v5.9.0)
2. Installs Flux (Flux CLI v2.10.2) and reconciles from the committed `clusters/local` state
3. Waits for all Kustomizations to be ready
4. Executes the hello-goodbye pipeline run
5. Fires a GitLab webhook and verifies the triggered pipeline run

When a step fails it records diagnostics as workflow annotations (kubectl state, controller logs, PipelineRun status), readable from the run page without cluster access. The older `.github/workflows/create-cluster.yml` (manual dispatch, requires a GitHub token with `repo_status` and `public_repo` scopes) is superseded by e2e-test.yml.

## Component Versions

This repository uses the following pinned versions (last updated: December 2026):

### Tekton Components
- **Tekton Pipelines**: v1.19.0 (released Nov 2026)
- **Tekton Dashboard**: v0.75.0 (released Dec 2026)
- **Tekton Triggers**: v0.37.5 (released Dec 2026)
- **Tekton CLI (tkn)**: v0.47.1 (released Dec 2026)

### Catalog Tasks
- **git-clone**: v0.10
- **buildah**: v0.9
- **buildpacks**: v0.6

### Infrastructure
- **Flux CD**: v2.10.2 (components and CLI)
- **K3d**: v5.9.0

### CI/CD
- **GitHub Actions**: actions/checkout@v6
- All tool versions are explicitly pinned in `.github/workflows/e2e-test.yml` for reproducible builds
