# Online Bookstore

**SSED ESE Set A (AI316B)**

Mohammad Fahim · University roll number 2400291520153 · Section C

The Campus Bookstore lets users browse a catalogue and place demo orders. Nginx serves the React frontend and routes API requests to Express. PostgreSQL stores the catalogue. The application runs on a local Kind cluster, with Prometheus collecting metrics and Grafana displaying them and evaluating alerts.

## Submission links

| Item | Link |
| --- | --- |
| GitHub fork | [Mohammad-Fahim05/SSED-ESE-Set-A](https://github.com/Mohammad-Fahim05/SSED-ESE-Set-A) |
| Project source | [`codex/bookstore-deployment`](https://github.com/Mohammad-Fahim05/SSED-ESE-Set-A/tree/codex/bookstore-deployment) |
| Instructor pull request | [PR #21](https://github.com/atindeRR/SSED-ESE-Set-A/pull/21) |
| Setup, application URLs, and verification | [Project README](https://github.com/Mohammad-Fahim05/SSED-ESE-Set-A/blob/codex/bookstore-deployment/README.md) |
| Submission report and screenshots | [Report](https://github.com/Mohammad-Fahim05/SSED-ESE-Set-A/blob/codex/bookstore-deployment/docs/submission-report.md) · [Evidence](https://github.com/Mohammad-Fahim05/SSED-ESE-Set-A/tree/codex/bookstore-deployment/docs/screenshots) |
| Original assignment | [Instructor’s Set A repository](https://github.com/atindeRR/SSED-ESE-Set-A) |

## Q1 — Containerization and deployment

The React frontend uses a multi-stage Docker build with Nginx as the runtime. The Express backend uses a production Node image. On Kubernetes, both services run alongside PostgreSQL in the `bookstore` namespace. The frontend uses a NodePort, while the API and database use internal ClusterIP Services. The deployment also uses a ConfigMap, a Secret, health probes, resource limits, and a 1 GiB PostgreSQL persistent volume claim.

- [Frontend image · `fahim05/bookstore-frontend:1.0`](https://hub.docker.com/r/fahim05/bookstore-frontend/tags)
- [Backend image · `fahim05/bookstore-backend:1.0`](https://hub.docker.com/r/fahim05/bookstore-backend/tags)
- [Kubernetes manifests](https://github.com/Mohammad-Fahim05/SSED-ESE-Set-A/tree/codex/bookstore-deployment/k8s) and [deployment script](https://github.com/Mohammad-Fahim05/SSED-ESE-Set-A/blob/codex/bookstore-deployment/scripts/deploy.ps1)

The catalogue loaded, a demo order returned **HTTP 201**, and a test book survived a PostgreSQL pod restart.

## Q2 — Monitoring and alerting

Prometheus scrapes the backend API, kube-state-metrics, and kubelet cAdvisor. The **Online Bookstore Monitoring** dashboard shows request rate, HTTP status totals, backend CPU usage, and backend pod readiness. The Grafana rule fires when the HTTP 5xx rate remains above 5% for two minutes, with at least 20 estimated requests in the five-minute window.

All three targets were **UP**, all three required PromQL queries returned data, and a controlled HTTP 503 test took the alert from **Pending** to **Firing**.

- [Prometheus configuration](https://github.com/Mohammad-Fahim05/SSED-ESE-Set-A/blob/codex/bookstore-deployment/prometheus/prometheus.yml) and [PromQL queries](https://github.com/Mohammad-Fahim05/SSED-ESE-Set-A/blob/codex/bookstore-deployment/prometheus/queries.txt)
- [Grafana dashboard JSON](https://github.com/Mohammad-Fahim05/SSED-ESE-Set-A/blob/codex/bookstore-deployment/grafana/online-bookstore.json) and [alert configuration](https://github.com/Mohammad-Fahim05/SSED-ESE-Set-A/blob/codex/bookstore-deployment/grafana/alerting.yaml)
