# Deployment and Monitoring of an Online Bookstore

**SSED ESE Set A (AI316B)**

Mohammad Fahim · University roll number 2400291520153 · Section C

The application uses React and Nginx for the storefront, Express for the API, and PostgreSQL for the catalogue. The Kubernetes deployment includes Prometheus and Grafana for monitoring.

[Project source](https://github.com/Mohammad-Fahim05/SSED-ESE-Set-A/tree/codex/bookstore-deployment) · [Instructor PR #21](https://github.com/atindeRR/SSED-ESE-Set-A/pull/21) · [Verification evidence](https://github.com/Mohammad-Fahim05/SSED-ESE-Set-A/tree/codex/bookstore-deployment/docs/screenshots)

## Setup instructions

Start Docker Desktop with Linux containers. Install Git, PowerShell, `kubectl`, and Kind, or use an existing Kubernetes cluster with a default StorageClass.

### 1. Clone the submitted branch

```powershell
git clone --branch codex/bookstore-deployment https://github.com/Mohammad-Fahim05/SSED-ESE-Set-A.git
cd SSED-ESE-Set-A
```

### 2. Set up Kubernetes and deploy

For a fresh local Kind cluster, run `kind create cluster --name bookstore`. If the Kind cluster already exists, select it with `kubectl config use-context kind-bookstore`. On another cluster, select its context before deploying.

```powershell
kubectl config current-context
kubectl get nodes
kubectl get storageclass
.\scripts\deploy.ps1
```

The script deploys PostgreSQL, the API, and the frontend to `bookstore`, then deploys Prometheus, Grafana, and kube-state-metrics to `monitoring`. It creates the credentials and applies the PostgreSQL storage claim. The app images are [`fahim05/bookstore-frontend:1.0`](https://hub.docker.com/r/fahim05/bookstore-frontend/tags) and [`fahim05/bookstore-backend:1.0`](https://hub.docker.com/r/fahim05/bookstore-backend/tags).

### 3. Open the local ports

Run each command in a separate PowerShell window and leave the windows open.

```powershell
kubectl -n bookstore port-forward svc/frontend 8180:80
kubectl -n bookstore port-forward svc/backend 3301:3000
kubectl -n monitoring port-forward svc/prometheus 9090:9090
kubectl -n monitoring port-forward svc/grafana 3300:3000
```

## Application URLs

These addresses work on the machine running the port-forwards.

| Page or endpoint | URL |
| --- | --- |
| Bookstore | `http://localhost:8180` |
| Catalogue API | `http://localhost:8180/api/books` |
| Backend readiness | `http://localhost:3301/health?ready=1` |
| Backend metrics | `http://localhost:3301/metrics` |
| Prometheus targets | `http://localhost:9090/targets` |
| Grafana dashboard | `http://localhost:3300/d/online-bookstore` |

Sign in to Grafana as `admin`. Read the generated password locally with PowerShell.

```powershell
$encoded = kubectl -n monitoring get secret grafana-credentials -o jsonpath='{.data.password}'
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($encoded))
```

## Verification steps

1. **Check the Kubernetes resources.** Confirm that the application pods are Ready, the frontend Service shows NodePort 30080, and the PostgreSQL claim is Bound.

   ```powershell
   kubectl -n bookstore get pods
   kubectl -n bookstore get svc
   kubectl -n bookstore get pvc
   ```

2. **Check the storefront and API.** Open the bookstore, confirm that the two starter books load, and click **Place demo order**. The verification script sends a demo order and checks for HTTP 201, backend readiness, and the HTTP request metric.
3. **Check Prometheus.** Open the targets page and confirm that the bookstore backend, kube-state-metrics, and cAdvisor are UP. Generate a few catalogue and order requests and allow at least two 15-second scrapes. Run the verification script to check the three required PromQL queries.

   ```powershell
   .\scripts\verify.ps1
   ```

   The queries measure API requests per second, request totals by HTTP status, and CPU cores used by containers in the bookstore namespace. The exact expressions are in [`prometheus/queries.txt`](https://github.com/Mohammad-Fahim05/SSED-ESE-Set-A/blob/codex/bookstore-deployment/prometheus/queries.txt).
4. **Check Grafana.** Open **Online Bookstore Monitoring** and verify that it shows API request rate, status-code totals, backend CPU, and ready backend pods. To reproduce the alert on the local test cluster, run `.\scripts\alert-demo.ps1` with the frontend port-forward open. The script sends controlled HTTP 503 responses so you can watch the rule move from Pending to Firing. Restart the backend port-forward when the demo finishes.
5. **Check persistence on the local test cluster.** Run `.\scripts\verify.ps1 -CheckPersistence`. It adds a test book, restarts PostgreSQL, and checks that the same book is still in the catalogue.

The [submission report](https://github.com/Mohammad-Fahim05/SSED-ESE-Set-A/blob/codex/bookstore-deployment/docs/submission-report.md) records the successful order, database restart, Prometheus queries, dashboard, and alert evaluation. The [original question paper](https://github.com/atindeRR/SSED-ESE-Set-A) contains the assignment requirements.
