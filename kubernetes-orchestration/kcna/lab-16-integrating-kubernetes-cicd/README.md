# Lab 16: Integrating Kubernetes with CI/CD Pipelines

Hands-on lab from the DevOps and Cloud Labs (Kubernetes orchestration, KCNA track) at Al Nafi.

**Status: work in progress.** Manual build, deploy and rollback are done. The GitHub Actions run and the multi-environment step are not yet verified (see below).

## Scenario
Build a CI/CD setup for a small Node.js app: containerise it, deploy it to a local Minikube cluster, define a GitHub Actions pipeline (test, build and push, deploy) plus a rollback workflow, and practise rolling back a bad release.

## What I did
1. **App and image:** Express app with `/` and `/health`, a Dockerfile (node:18-alpine, non-root user), and Kubernetes manifests (3-replica Deployment with liveness and readiness probes, LoadBalancer Service).
2. **Workflows:** `ci-cd.yaml` (test, build and push to Docker Hub, deploy with kubectl) and `rollback.yaml` (manual `workflow_dispatch` that runs `kubectl rollout undo`).
3. **Local cluster:** started Minikube (docker driver, ingress and metrics-server addons) and built the image for it.
4. **Manual deploy:** deployed with `kubectl apply`, reached the service through `minikube service --url`.
5. **Rollback:** pushed a deliberately broken app version and rolled back with `kubectl rollout undo`.
6. **Environments:** kustomize overlays for staging (1 replica) and production (5 replicas).

## Results
- The container ran locally and `/` and `/health` returned the expected JSON.
- The deployment reached 3/3 ready pods, and the service answered through the Minikube URL with `{"message":"Hello from Kubernetes CI/CD Pipeline!","version":"1.0.0",...}` and `{"status":"healthy"}`.
- `kubectl rollout undo` completed and the service kept responding afterwards.
- Both workflow files and the source are pushed to GitHub.

## Problems I ran into
- **Typo in the Dockerfile:** I had `CMD ["nom", "start"]`, so the container exited with `Cannot find module '/app/nom'` and all three pods went into CrashLoopBackOff. Fixing it to `npm`, rebuilding and reloading the image fixed it.
- **Image not available to the cluster:** after `eval $(minikube docker-env)`, `docker build` failed with buildkit errors because this Minikube uses containerd. I used `minikube image build` and `minikube image load`, and set `imagePullPolicy: Never` so the cluster uses the local image.
- **Registry DNS and timeouts:** one build failed with `lookup registry-1.docker.io ... server misbehaving`, then a timeout. Ping and `curl` to the registry worked, and the build succeeded when retried, so it looked like a transient network problem. I did not find the root cause.
- **Low disk warning:** Minikube reported Docker at 94% of capacity on start.
- **Manifest typo:** one `sed` produced `image: cicd-app: v1.0.0` (with a space). It was corrected before the successful deploy.
- **Kustomize failed:** `kubectl apply -k` rejected `../../deployment.yaml` because kustomize does not allow resources outside the overlay directory. I restructured into `base/` and overlays (see repo).

## Not verified / limitations
- **GitHub Actions run:** I did not capture a pipeline run. The deploy job needs a `KUBECONFIG` secret, but my Minikube API server is at a private address (192.168.49.2), which GitHub-hosted runners cannot reach. The workflow therefore cannot deploy to this cluster as written. The build and push job also needs `DOCKER_USERNAME` and `DOCKER_PASSWORD` secrets.
- **The rollback test did not exercise the pipeline.** Because no pipeline deployed the broken version, the cluster never ran it. The cluster only had revisions of the same image, so `kubectl rollout undo` proved the command works but not a real recovery from a bad release.
- **Version stayed 1.0.0:** after changing the default version to 1.1.0 in `app.js`, the service still reported 1.0.0, because the Deployment sets `APP_VERSION=1.0.0` explicitly and nothing rebuilt or redeployed the image.
- **Automated rollback via the GitHub workflow** was not run, for the same connectivity reason.

## What I learned
- A crash-looping pod shows its cause in `kubectl logs` and `docker logs`; the "module not found" message pointed straight at the typo.
- With Minikube, the image must exist inside the cluster's runtime, and `imagePullPolicy: Never` keeps Kubernetes from trying to pull it.
- A CI/CD pipeline that deploys to a cluster needs a cluster the CI runner can reach; a local Minikube is not reachable from hosted runners without a tunnel or a self-hosted runner.
- `kubectl rollout undo` only helps if the bad version was actually rolled out.
- Kustomize overlays should reference a `base` directory rather than files outside their own folder.

## Repo contents
- `app.js`, `package.json`, `Dockerfile`
- `k8s-manifests/`: deployment, service, and kustomize base and overlays
- `.github/workflows/`: `ci-cd.yaml` and `rollback.yaml`

No secrets are included. Pipeline secrets are configured in GitHub, not in the repo.

## Tools
Kubernetes (Minikube), kubectl, kustomize, Docker, GitHub Actions, Node.js, Bash
