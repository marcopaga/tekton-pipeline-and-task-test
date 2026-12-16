# Tekton CI Demo

A self-contained demo of a Tekton CI system, deployed with Flux GitOps onto a throwaway k3d cluster. A secret-free GitHub Actions workflow rebuilds the cluster on every push to `main` and proves the whole chain end to end: Flux reconciles the Tekton stack, a sample PipelineRun finishes, and a simulated GitLab webhook kicks off a second, parameterized PipelineRun.

```mermaid
flowchart TD
    gitlab["GitLab push webhook<br/>POST localhost:8081"]

    subgraph triggers["Tekton Triggers"]
        el["EventListener<br/>gitlab-listener"]
        ic["Interceptor<br/>verify token"]
        bind["TriggerBinding<br/>git-revision, git-repository-url"]
        tpl["TriggerTemplate"]
        el --> ic --> bind --> tpl
    end

    subgraph runtime["Tekton Pipelines"]
        pr["PipelineRun<br/>show-parameter-triggered-*"]
        tr["TaskRun"]
        task["Task<br/>echo-parameter"]
        step["step: hello<br/>echo repo + revision"]
        pr --> tr --> task --> step
    end

    gitlab --> el
    tpl -->|"creates"| pr
    dash["Tekton Dashboard"] -.->|"observes"| pr
```

## Architecture

Flux watches this repository and reconciles four Kustomizations in dependency order. Each applies one directory of manifests to the cluster.

```mermaid
flowchart TD
    repo[("GitHub repository<br/>branch main")]
    repo --> gitrepo["GitRepository flux-system<br/>polled every 1m"]
    gitrepo --> entry["Kustomization flux-system<br/>clusters/local"]
    entry --> base["tekton-base<br/>Tekton Pipelines v1.19.0<br/>Tekton Dashboard v0.75.0"]
    base --> tasks["tekton-tasks<br/>Catalog tasks<br/>git-clone, buildah, buildpacks"]
    tasks --> ci["tekton-ci-config<br/>Demo pipelines and tasks<br/>hello-goodbye, show-parameter"]
    ci --> triggers["tekton-triggers<br/>EventListener, interceptor, RBAC"]
```

`tekton-base` installs the Pipelines runtime and the Dashboard. The three Kustomizations that follow target the `tekton-pipelines` namespace. Tekton labels that namespace and `tekton-pipelines-resolvers` with `pod-security.kubernetes.io/enforce: restricted`, so the demo pods have to satisfy the restricted profile. The tasks run as non-root user 65532 with all capabilities dropped and a seccomp profile in place, and the PipelineRuns forward a matching pod security context through `taskRunTemplate`.

## Components

| Component | Version | Role |
|---|---|---|
| Tekton Pipelines | v1.19.0 | Pipeline runtime |
| Tekton Dashboard | v0.75.0 | Web UI |
| Tekton Triggers | v0.37.5 | Event-driven PipelineRuns from GitLab webhooks |
| Flux | v2.10.2 | GitOps reconciliation |
| k3d | v5.9.0 | Local Kubernetes clusters |

## Repository layout

- `clusters/local/`: Flux entry points. `flux-system/gotk-sync.yaml` holds the GitRepository and the bootstrap Kustomization; the four `tekton-*.yaml` files point at the directories below.
- `tekton-base/`: upstream Tekton Pipelines and Dashboard manifests.
- `tekton-tasks/`: tasks imported from the Tekton Catalog (git-clone, buildah, buildpacks).
- `tekton-triggers/`: EventListener, GitLab interceptor, RBAC and ingress for push events.
- `tekton-ci-config/`: the demo pipelines and tasks (hello-goodbye, show-parameter).
- `hello-goodbye-pipeline-run.yaml`: a PipelineRun you can apply by hand.
- `gitlab-push-event.json` and `trigger-tekton.sh`: a canned GitLab push event and the script that posts it.

## Spin up a cluster locally

You need k3d, kubectl, the flux CLI and tkn on your path.

```sh
k3d cluster create -p "8081:80@loadbalancer" --agents 2
kubectl config use-context k3d-k3s-default
flux install
kubectl apply -f clusters/local/flux-system/gotk-sync.yaml
```

`gotk-sync.yaml` points Flux at this repository's public `main` branch, so no token is involved. Watch the reconciliation:

```sh
kubectl get kustomizations,gitrepositories -n flux-system -w
```

Once the four Tekton Kustomizations report Ready, the stack is up. Flux keeps reconciling from the committed `main` branch, so local edits only take effect after you push them, or after you patch the GitRepository to track another branch.

## Run a pipeline

```sh
kubectl create -n tekton-pipelines -f hello-goodbye-pipeline-run.yaml
tkn pipelinerun logs <name> -n tekton-pipelines -f
```

## Trigger a pipeline from a webhook

`trigger-tekton.sh` posts the canned GitLab push event to the EventListener on localhost:8081. The interceptor validates the token, pulls the revision and repository URL out of the payload, and the listener creates a PipelineRun labelled with the event ID:

```sh
./trigger-tekton.sh 2>/dev/null    # prints {"eventID":"..."}
kubectl get pipelineruns -n tekton-pipelines -l triggers.tekton.dev/triggers-eventid=<eventID>
tkn pipelinerun logs <triggered-run> -n tekton-pipelines
```

The triggered run echoes the revision and repository URL from the webhook payload in its logs.

## Dashboard

```sh
kubectl -n tekton-pipelines port-forward svc/tekton-dashboard 9097:9097
```

Then open http://localhost:9097.

## End-to-end CI

`.github/workflows/e2e-test.yml` runs on every push to `main` and on manual dispatch. It builds a fresh k3d cluster, installs Flux, reconciles from the committed state, runs the hello-goodbye PipelineRun to completion, fires the webhook, and verifies the triggered PipelineRun. It needs no repository secrets and writes nothing back to the repo.

```mermaid
flowchart TD
    push["Push to main or manual dispatch"] --> runner["GitHub Actions runner"]
    runner --> cluster["Create k3d cluster<br/>install Flux"]
    cluster --> reconcile["Reconcile committed state<br/>wait for Tekton Kustomizations"]
    reconcile --> pr["hello-goodbye PipelineRun<br/>to Succeeded"]
    pr --> webhook["Fire GitLab webhook<br/>verify triggered PipelineRun"]
    webhook --> teardown["Delete cluster<br/>report result"]
```

When a step fails, the workflow records diagnostics as workflow annotations: kubectl state, controller logs and PipelineRun status, readable straight from the run page.

## Legacy: create-cluster.yml

`.github/workflows/create-cluster.yml` is the older bootstrap flow. It wants a GitHub token with the `repo_status` and `public_repo` scopes and only runs on manual dispatch. The e2e-test workflow supersedes it.