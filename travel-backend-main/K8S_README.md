# Kubernetes deployment and GitHub Actions CI/CD

This repository contains Kubernetes manifests and a GitHub Actions workflow to build, push, and (optionally) deploy the `travel-backend` Spring Boot application.

Files added:

- `k8s/deployment.yaml` - Deployment manifest (image placeholder `REPLACE_IMAGE`).
- `k8s/service.yaml` - ClusterIP Service (80 -> 8080).
- `k8s/ingress.yaml` - Example Ingress (replace host and ensure an Ingress controller exists).
- `k8s/secret-example.yaml` - Template for sensitive settings (customize before use).
- `.github/workflows/ci-cd.yml` - GitHub Actions workflow to build the JAR, build/push the Docker image to GHCR and deploy to Kubernetes using a `KUBECONFIG` secret.

Quick start — local/manual steps

1. Build Docker image locally (example using GHCR):

```powershell
docker build -t ghcr.io/<YOUR_GH_USERNAME>/travel-backend-main:latest .
```

2. Push image to GHCR (login with a PAT that has `write:packages` scope):

```powershell
echo <YOUR_PAT> | docker login ghcr.io -u <YOUR_GH_USERNAME> --password-stdin
docker push ghcr.io/<YOUR_GH_USERNAME>/travel-backend-main:latest
```

3. Deploy to Kubernetes (manual): replace `REPLACE_IMAGE` in `k8s/deployment.yaml` with your image and run:

```powershell
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
# optional
kubectl apply -f k8s/secret-example.yaml
kubectl apply -f k8s/ingress.yaml
```

CI/CD via GitHub Actions

1. Create a new GitHub repository (if not already). Push this project to that repo:

```powershell
git remote add origin https://github.com/<YOUR_GH_USERNAME>/<REPO>.git
git branch -M main
git push -u origin main
```

2. Secrets to add to the repository (Settings → Secrets and variables → Actions):

- `KUBECONFIG` — the kubeconfig file contents (plain text). If you prefer, you can store a base64 value and change the workflow to decode.
- `GITHUB_TOKEN` — provided automatically. The workflow uses it for GHCR login.

3. The workflow will build the JAR, build and push the Docker image to GHCR, then deploy to the k8s cluster if `KUBECONFIG` is defined.

Notes & next steps

- If you prefer Docker Hub, modify `.github/workflows/ci-cd.yml` to login to Docker Hub and change the image tag to `docker.io/<user>/travel-backend-main:latest`.
- Tune resource requests/limits and configure environment variables or mounts for database credentials (use Secrets and envFrom in the Deployment).
- Replace health check paths if your app does not expose `/actuator/health`.

If you want, I can:

- create a `kustomization.yaml` to support environment overlays (dev/prod),
- add a `values.yaml` for Helm and scaffold a Helm chart instead of raw manifests, or
- prepare a ready-to-run GitHub Actions workflow that also publishes the Docker image to Docker Hub.
