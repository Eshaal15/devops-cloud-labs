# Lab 16: Integrating Kubernetes with CI/CD Pipelines

Part of my Kubernetes and Cloud Native Associate (KCNA) practice labs in the Al Razzaq program at Al Nafi.

**Status: in progress.** Tasks 1 to 4 are done. Tasks 5 to 8 (GitHub repository and secrets, running the pipeline, rollback, multi-environment) are still to do.

## Goal
Build a pipeline that tests, builds, pushes and deploys a containerised app to Kubernetes, with a rollback path:
- A small Node.js app with a Dockerfile and Kubernetes manifests
- A GitHub Actions workflow (test, build and push, deploy) and a manual rollback workflow
- A local Minikube cluster to test the manifests first

## Environment
Al Nafi cloud lab machine (Ubuntu) with Docker, kubectl and a single-node Minikube cluster. Minikube here uses the **containerd** runtime.

## What I have done
- **Task 1:** wrote the app (`/` and `/health` endpoints), the Dockerfile, a 3-replica Deployment with liveness and readiness probes, and a LoadBalancer Service.
- **Task 2:** wrote `ci-cd.yaml` (test, build-and-push, deploy) and `rollback.yaml` (manual workflow with an optional revision). They have not run yet.
- **Task 3:** started Minikube and enabled the ingress and metrics-server addons.
- **Task 4:** built the image, tested it locally with `curl`, and deployed it. The Deployment reached 3/3 ready, and the service URL returned `{"message":"Hello from Kubernetes CI/CD Pipeline!","version":"1.0.0",...}` and `{"status":"healthy"}` on `/health`.

## Problems I ran into
- **CrashLoopBackOff, then a container that exited at once.** `kubectl logs` and `docker logs` showed `Cannot find module '/app/nom'`. `docker inspect` showed the command was `nom start`. The Dockerfile had a typo (`CMD ["nom", "start"]` instead of `npm`). I fixed it, rebuilt, loaded the image into Minikube and ran `kubectl rollout restart`. All three pods became Ready.
- **`eval $(minikube docker-env)` did not work.** With the containerd runtime it is experimental, and `docker build` failed trying to boot BuildKit (`404 page not found`). I unset `DOCKER_HOST` and `DOCKER_CONTEXT`, then built with `minikube image build` and later with the host Docker followed by `minikube image load`.
- **Intermittent network failures.** `docker build` failed twice with DNS lookup and timeout errors for `registry-1.docker.io`. `ping` and `curl` to the registry worked, and the build succeeded on a later retry.
- **Manifest edit mistake.** A `sed` command left a space in the image reference (`cicd-app: v1.0.0`), which I corrected by hand.
- **Disk space warning.** Minikube reported Docker at 94% of capacity.

## Notes on the pipeline (not yet tested)
- The workflow uses `npm ci`, which needs a `package-lock.json`. The repo does not have one yet.
- The deploy job logs in with a kubeconfig from a secret. My Minikube kubeconfig points to local file paths and a private IP (`192.168.49.2`), so a GitHub-hosted runner cannot reach this cluster. I will need to see how this behaves when the pipeline runs.

## Still to do
1. Create the standalone `k8s-cicd-lab` repo (workflows only run at a repo root) and add the secrets.
2. Run the pipeline, then the failed-deployment and rollback exercises.
3. Add the staging and production kustomizations.
4. Update this README with real results.
