# StockPilot

StockPilot is an original **multi-warehouse inventory and procurement platform**. It manages supplier-linked products, physical stock, customer reservations, transfers and purchase orders. FastAPI and PostgreSQL enforce stock rules; React and TypeScript provide the operational workspace; Redis and Celery refresh reports in the background. The delivery platform includes Docker, Kubernetes, Helm, security gates, Prometheus/Grafana, Argo CD and Terraform.

## Trace an inventory change

Start with ten units available at one warehouse. Reserve three, then try to transfer eight to another warehouse. Only seven are available, so the transfer should fail without changing either balance. Release the reservation and retry. Compare the resulting movement history with the on-hand balances.

Explore the [backend](backend/), [workspace](frontend/) and [deployment files](deploy/) alongside the walkthrough.

## Product walkthrough

| Workspace | Behaviour |
|---|---|
| Overview | Inventory value, on-hand/reserved/available units, warehouse distribution, category mix, low-stock recommendations and recent movements |
| Inventory | Search and manage products, categories, suppliers, reorder thresholds and warehouse balances; export CSV |
| Movements | Receive, issue or transfer stock, with transaction-backed history and idempotent requests |
| Reservations | Reserve available units, release a reservation or fulfil it into a stock issue |
| Purchase orders | Create/edit multi-line drafts, place orders, receive all lines atomically or cancel valid states |
| Warehouses | Create warehouses and inspect network stock distribution |
| Suppliers | Manage supplier records and lead times while preserving references used by inventory history |
| Reports | Read live replenishment signals, queue a background snapshot and retrieve a timestamped cached report |

The interface includes responsive navigation, typed forms, search, validation, loading states and recoverable errors. Explicit demo seeding creates **8 products, 2 suppliers, 2 warehouses, 16 opening receipts and 931 units**. These are fictional examples.

## Rules beyond CRUD

**Available = on hand − reserved.** A transfer cannot consume units promised by a reservation. It updates both warehouses and records its movement in one transaction.

**Retries are explicit.** Movements and reservations carry unique idempotency keys and payload fingerprints. Identical retries return the existing result; conflicting reuse is rejected. Purchase receipts use deterministic movement keys.

**Lifecycles are constrained.** A draft order can be edited; an ordered order can be received; received orders cannot be edited or received twice. A closed reservation cannot change to a conflicting final state. Supplier and quantity validation belongs in the API and UI.

**Shared state lives in the database.** PostgreSQL row locks coordinate competing stock updates. Stable product lock ordering reduces deadlock risk. Unique keys, foreign keys and check constraints protect balances and history. SQLite tests verify rules but do not prove PostgreSQL concurrency behaviour.

## Architecture and stack

```mermaid
flowchart LR
    Browser[React + TypeScript] --> Proxy[NGINX / Ingress]
    Proxy --> API[FastAPI replicas]
    API --> DB[(PostgreSQL + PVC)]
    API --> Redis[(Redis broker / cache)]
    Beat[Celery beat] --> Redis
    Redis --> Worker[Celery workers]
    Worker --> DB
    Worker --> Redis
    Prometheus -->|scrape /metrics| API
    Grafana --> Prometheus
    Git[Git desired state] --> Argo[Argo CD]
    Argo -.-> API
```

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | React, TypeScript, Vite, NGINX | Operational views, forms and API proxy |
| API | FastAPI, Pydantic, SQLAlchemy | Validated requests, stock rules and OpenAPI |
| Durable state | PostgreSQL 17, Alembic | Inventory ledger, relationships and migrations |
| Async work | Redis 7.4, Celery worker/beat | Reports; PostgreSQL remains authoritative |
| Packaging | Multi-stage Docker images, Compose | Reproducible service topology |
| Orchestration | Kubernetes, Helm | Replicas, probes, services, storage and scaling |
| Delivery | GitHub Actions, GHCR, Argo CD | Gates, SHA-tagged images and GitOps promotion |
| Monitoring | Prometheus, Grafana, JSON logs | Requests, latency, status codes and alerts |
| Cloud | Terraform, AWS VPC/EKS/EBS | Reviewable infrastructure and teardown |

Live reports query the database. Cached reports include a generation timestamp and expire after 180 seconds; Celery beat requests refreshes every 60 seconds. A Redis outage is reported by affected endpoints. Cached data never owns inventory truth.

## Run locally

From the repository root, with Docker and Compose available:

```bash
cp .env.example .env
# Edit .env: set POSTGRES_PASSWORD to a strong URL-safe value.
docker compose up --build -d
docker compose ps
```

| URL | Purpose |
|---|---|
| `http://localhost:3000` | Application |
| `http://localhost:8000/docs` | Interactive OpenAPI |
| `http://localhost:8000/health` | Process health |
| `http://localhost:8000/ready` | Database readiness |
| `http://localhost:8000/metrics` | Prometheus metrics |

Compose starts PostgreSQL, Redis, a migration/seed job, API, worker, scheduler and frontend. Migration must finish before the API starts. Ports bind to localhost. Named volumes preserve data across restarts. `docker compose down` stops services; adding `-v` deletes named volumes and their data. [The operations guide](docs/operations-guide.md) covers Python/Node development, tests and recovery.

## CI/CD and security

```mermaid
flowchart LR
    Change[Push / PR] --> Tests[Backend + frontend checks]
    Change --> Security[Source / dependencies / secrets / IaC]
    Tests --> Images[Build + scan both images]
    Security --> Images
    Images --> Kind[kind + Helm + smoke tests]
    Kind --> Promote[Promote commit SHA]
    Promote --> Argo[Argo CD reconciliation]
```

[The workflow](.github/workflows/ci.yml) defines seven jobs: backend, frontend, source security, infrastructure, images, deployment and promotion. Checks include Ruff, pytest/coverage, TypeScript/Vite, Bandit, Semgrep, pip-audit, npm audit, Gitleaks and Trivy IaC/image scanning. Image gates block HIGH/CRITICAL findings. Main-branch release images use Git commit SHA tags; pull requests validate changes without publishing or promotion.

The deployment job creates temporary kind infrastructure, installs Helm, tests the API and worker/cache path and cleans up. **A workflow file is not evidence of a successful hosted run.** No hosted CI execution or GHCR publication is claimed here.

Runtime controls include non-root application containers, restricted capabilities, resource limits, read-only filesystems where supported, explicit secrets and NetworkPolicies. The current product has **no sign-in or RBAC**; keep write APIs private for demonstrations. PostgreSQL and Redis are persistent single-instance demo services, not highly available database clusters. See [security boundaries](security/README.md).

## Kubernetes, monitoring and GitOps

The Helm chart defines two API, two frontend and two worker replicas, one scheduler, PostgreSQL and Redis PVCs, one migration job, ClusterIP Services, Ingress, ConfigMap/external Secret, probes, disruption budgets and NetworkPolicies. An API HPA targets 70% CPU with 2–8 replicas. HPA scales pods within available node capacity; automatic node scaling is separate.

The API exports HTTP request counters and duration histograms. Monitoring resources include a ServiceMonitor, four alerts and an eight-panel Grafana dashboard. JSON logs include method, route, status and elapsed time. [Monitoring instructions](deploy/monitoring/README.md) explain setup and verification.

[Argo CD configuration](deploy/gitops/README.md) connects the chart to Git-tracked release values and reconciliation. Actual Healthy/Synced status, drift recovery and live metric graphs remain runtime evidence to capture.

## Terraform and AWS boundary

Terraform defines a VPC, two public and two private subnets across two availability zones, EKS managed workers, KMS, EBS CSI/Pod Identity, API logs and VPC flow logs. The default avoids NAT charges by placing demo workers in public subnets with public IPs. NAT is opt-in and moves workers to private subnets; both choices and their limits are documented.

Cloud deployment has not been verified. See [the Terraform guide](deploy/terraform/README.md) for provisioning and teardown. Use a disposable environment and review costs before applying changes.

## Verification

Run the backend tests with pytest and the frontend checks with Node 24. [The operations guide](docs/operations-guide.md) covers local setup. The chart and GitOps configuration require published images. Authentication and role-based access are required before exposing this demo to the internet.

## Credits

The infrastructure design draws on [Nensi Ravaliya’s DevOps material](https://github.com/Nency-Ravaliya/devops-heros).
