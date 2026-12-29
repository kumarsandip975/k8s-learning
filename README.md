# Kubernetes Learning Project

Hands-on Kubernetes practice by Sandip Kumar — learning by building, not just reading theory.

## What this project does

Deploys an nginx web app (3 replicas) to a local Kubernetes cluster,
with configuration managed through ConfigMaps and the whole setup
validated and deployed automatically via GitHub Actions.

## Architecture

- **Deployment** (`web.yaml`) — 3 nginx pods, rolling updates, self-healing
- **Service** (`service.yaml`) — stable address in front of the pods
- **ConfigMaps** (`config.yaml`) — app settings as environment variables,
  plus custom HTML served by nginx
- **CI** (`.github/workflows/validate.yaml`) — kubeconform validates all
  YAML on every pull request; broken config cannot merge
- **CD** (`.github/workflows/deploy-test.yaml`) — on merge to main,
  creates a temporary kind cluster in GitHub Actions, deploys the app,
  and smoke-tests the page with curl

## Run it locally

Requirements: Docker Desktop, kind, kubectl

    kind create cluster --name learn
    kubectl apply -f config.yaml
    kubectl apply -f web.yaml
    kubectl apply -f service.yaml
    kubectl port-forward service/web 8080:80

Then open http://localhost:8080

## Concepts practised

- Pods, Deployments, Services, ConfigMaps, Secrets
- Scaling and self-healing (delete a pod, watch it replaced)
- Rolling updates and rollback
- Declarative YAML + kubectl apply (Git as source of truth)
- Debugging: kubectl logs / describe / events / exec
- GitHub Actions CI/CD with pull-request workflow
- Secrets are never committed to Git

## Roadmap

- [ ] Namespaces and resource limits
- [ ] Health probes (readiness/liveness)
- [ ] Second service + service-to-service communication
- [ ] Ingress for a real URL
- [ ] Helm charts
