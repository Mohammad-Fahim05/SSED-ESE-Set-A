# Online Bookstore — SSED ESE Set A

| Student | University roll number | Course |
| --- | --- | --- |
| Mohammad Fahim | 2400291520153 | AI316B |

## Implementation

The React web app runs in Nginx, with Express and PostgreSQL deployed separately. The backend uses a database URL from environment settings. Kubernetes routes browser requests through the frontend NodePort and Nginx reverse proxy. A PVC holds PostgreSQL data across pod replacements. The app uses a ConfigMap, generated Secrets and HTTP health probes.

Prometheus scrapes the bookstore backend, kubelet cAdvisor and kube-state-metrics. The Grafana dashboard tracks request rate, requests by status, backend CPU and ready pods. Grafana evaluates the 5xx alert every 30 seconds and requires two consecutive minutes over 5%, with a five-minute minimum traffic count of 20.

## Verification

| Check | Status |
| --- | --- |
| React production build and npm lockfile installs | PASS |
| Compose configuration, PowerShell syntax and Kubernetes manifest schemas | PASS |
| Local API smoke test with PGlite | PASS |
| Frontend and backend Docker image builds | NOT TESTED |
| Docker Hub tags and pulls | NOT TESTED |
| Kubernetes Pods and Services, resource settings and endpoints | NOT TESTED |
| PostgreSQL PVC and restart persistence | NOT TESTED |
| Deployed frontend catalogue, HTTP 201 demo order, health and metrics | NOT TESTED |
| Prometheus targets and all three required queries | NOT TESTED |
| Four Grafana panels and alert firing | NOT TESTED |
| Runtime screenshots | NOT TESTED |

The local API test verified both seeded books, a successful demo order, health and readiness, and request and process metrics. A new book survived a PGlite restart. The test also checked that the demo endpoint is disabled by default and records an HTTP 503 when enabled. Docker Desktop did not expose a Linux engine in this session, and kubectl had no active cluster.

## Links and Moodle files

- [GitHub fork](https://github.com/Mohammad-Fahim05/SSED-ESE-Set-A)
- Instructor PR pending.
- [Bookstore](http://localhost:8080), [Prometheus](http://localhost:9090), and [Grafana](http://localhost:3000) use local port-forwards.
- Submit the fork and PR URLs, source and configuration, the project README, this report and the genuine screenshots listed in the [evidence checklist](screenshots/README.md).
