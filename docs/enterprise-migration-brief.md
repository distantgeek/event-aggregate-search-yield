# HISS Enterprise Migration — Technical Brief

## Current State Summary

Single-host homelab deployment: 4 Docker containers on TrueNAS, SQLite WAL for
persistence, Meilisearch for search, nginx reverse proxy with a Docker secret for auth,
APScheduler for cron, manual FestivalNet HTML drops, no auth, no TLS termination, no
observability, no HA, no multi-tenancy.

---

## 1. Infrastructure & Deployment

| Area | Current | Enterprise Target |
|---|---|---|
| **Hosting** | Single TrueNAS host, `sudo docker compose` | Kubernetes (EKS/GKE) or managed ECS; Helm chart or Terraform module |
| **TLS** | Terminated at NPM (Nginx Proxy Manager) on same host | TLS at load balancer (ALB/Cloud LB) + internal mTLS via service mesh (Istio/Linkerd) |
| **Secrets** | `.env` file `chmod 600`, Docker secret file for nginx header | Vault/KMS-backed secrets; env vars injected at runtime, never on disk |
| **CI/CD** | Push to `main` → GHCR build → manual `ssh` + `docker compose pull` | GitOps (ArgoCD/Flux): push to `main` → CI builds image → CD auto-deploys |
| **Image pinning** | `nginx:alpine`, `python:3.12-slim`, `getmeili/meilisearch:v1.13` — tag-pinned but not digest-pinned | Digest-pinned base images; automated Renovate/Dependabot for patch bumps |
| **Container runtime** | Docker Compose on TrueNAS | Container orchestration with health probes, readiness gates, rolling deploys |

## 2. Data Layer

| Area | Current | Enterprise Target |
|---|---|---|
| **Primary store** | SQLite WAL on a Docker volume | Managed PostgreSQL (RDS/Cloud SQL) — concurrent writes, replication, backups |
| **Search index** | Single Meilisearch container, local volume | Meilisearch Cloud or HA Meilisearch (3-node cluster with replicas); or migrate to managed Elasticsearch/OpenSearch for SLA-backed search |
| **Data migration** | `pipeline_data` Docker volume | S3/GCS for FestivalNet HTML drops; Postgres for event data; Meilisearch for search |
| **Backup** | None (Datasette is read-only, no backup strategy) | Automated daily pg_dump + Meilisearch snapshot to object storage; PITR for Postgres |
| **Schema migrations** | `CREATE TABLE IF NOT EXISTS` in Python | Alembic or managed migration service; versioned, reversible migrations |

## 3. Application Architecture

| Area | Current | Enterprise Target |
|---|---|---|
| **Frontend** | Single `index.html` served by nginx, queries Meilisearch directly from browser | React/Next.js SPA with API gateway; Meilisearch queries proxied through backend API (never expose search key to browser) |
| **API layer** | None — browser hits Meilisearch directly | FastAPI backend: auth, rate limiting, input validation, audit logging, CORS policy |
| **Auth** | None — anyone on LAN can search and see all events | OIDC/SAML SSO (Auth0/Okta); role-based access (admin, coordinator, viewer); API key management for integrations |
| **Pipeline** | Long-lived Python process with APScheduler | Temporal/Airflow DAG or managed scheduler; idempotent runs, retry policies, dead-letter queues, observability |
| **Multi-tenancy** | Single company, hardcoded 6-state region | Tenant isolation in Postgres (row-level or schema-level); per-tenant Meilisearch indexes or filtered search; configurable region/county scope |

## 4. Security

| Area | Current | Enterprise Target |
|---|---|---|
| **Network** | Meilisearch port 7700 exposed on host LAN; Datasette SSH-tunnel only | Zero-trust: all services in private subnets; API gateway is sole ingress; WAF (AWS WAF/Cloud Armor) in front |
| **Auth key exposure** | Search key embedded in frontend HTML (search-only, but still exposed) | Key never reaches browser; API gateway injects auth header server-side (current nginx pattern, but behind proper auth) |
| **PII** | `contact` field excluded from Meilisearch, stored in SQLite only | Encrypt PII at rest (AES-256-GCM column-level or pgcrypto); audit log all PII access; GDPR/CCPA data subject request handling |
| **SAST/DAST** | ESLint, Bandit, Semgrep, CodeQL, Retire.js, pip-audit, ShellCheck — all local/manual | Same tools in CI gates (block merge on high/critical findings); add DAST (OWASP ZAP) in staging; SCA in CI (Snyk/Trivy) |
| **Container security** | Non-root pipeline user (UID 1000); no image scanning in CI | Trivy/Grype scan in CI (block on critical CVEs); distroless or chainguard base images; `readOnlyRootFilesystem`, `drop ALL` capabilities, network policies |
| **Secrets rotation** | Manual `.env` edits | Automated rotation via Vault; Meilisearch master key rotation without downtime |

## 5. Observability & Reliability

| Area | Current | Enterprise Target |
|---|---|---|
| **Logging** | `json-file` driver, `max-size: 10m`, `max-file: 3` | Structured JSON logs → Loki/CloudWatch/Elasticsearch; centralized log aggregation; log-based alerts |
| **Metrics** | None | Prometheus metrics from pipeline (events fetched, dedup counts, sync lag, error rates); Meilisearch native Prometheus endpoint; Grafana dashboards |
| **Alerting** | None — manual `docker logs` inspection | PagerDuty/Opsgenie alerts on: pipeline failure, Meilisearch down, sync lag > 2 runs, error rate spikes |
| **Health checks** | Meilisearch `curl /health`; nginx `wget /`; pipeline has none | Kubernetes liveness/readiness probes on all services; pipeline exposes `/health` endpoint; circuit breakers on external API calls |
| **Tracing** | None | OpenTelemetry traces through pipeline (fetch → enrich → dedup → store → sync); correlation IDs across services |

## 6. Scalability

| Area | Current | Enterprise Target |
|---|---|---|
| **Pipeline concurrency** | Sequential fetcher calls, 400ms inter-query delay | Async HTTP (httpx/aiohttp); configurable concurrency; per-source rate limiting; backpressure on 429s |
| **Search** | Single Meilisearch node, 500-result limit | Meilisearch replicas for read scaling; or managed search service with auto-scaling |
| **Data volume** | ~1,900 events, single SQLite file | Postgres handles millions of rows; partitioned by year/region; connection pooling (PgBouncer) |
| **Geographic scope** | Hardcoded 6 states in `constants.py` | Configurable per-tenant region scope; dynamic county/state loading from config or database |

## 7. Data Quality & Governance

| Area | Current | Enterprise Target |
|---|---|---|
| **Dedup** | Jaccard ≥ 0.60, exact key on `name\|year\|locality` | Configurable thresholds; dedup audit log; manual merge/unmerge UI for coordinators |
| **Enrichment** | Three-tier county resolution from static Census JSON | Periodic Census data refresh; geocoding API fallback (Mapbox/Google Geocoding); address normalization service |
| **Source tracking** | `source_type` + `sources[]` list | Full provenance: source, fetch timestamp, confidence score, raw response hash; data lineage tracking |
| **Schema validation** | Python dataclass, no runtime validation | Pydantic models with strict validation; JSON Schema for API contracts; contract testing between services |

## 8. Compliance & Legal

| Area | Current | Enterprise Target |
|---|---|---|
| **FestivalNet ToS** | Manual HTML export, no automated scraping (compliant) | Documented ToS compliance policy; audit trail of data provenance; legal review for each new source |
| **Privacy** | No PII in search index; no user data collected | Privacy policy; cookie consent (if tracking added); data retention policies; right-to-deletion workflows |
| **SOC 2 / ISO 27001** | Not applicable (homelab) | Policy framework, access controls, encryption at rest/transit, audit logging, incident response plan, annual pen testing |

## 9. Testing & Quality

| Area | Current | Enterprise Target |
|---|---|---|
| **Unit tests** | 157 pytest tests, mocked HTTP | Maintain + add contract tests for external APIs; integration tests against real Postgres/Meilisearch containers |
| **E2E** | Playwright with mock Meilisearch response | Playwright against staging environment; visual regression; accessibility (WCAG 2.1 AA) testing |
| **Load/stress** | None | k6/Locust load tests; Meilisearch query latency SLAs; pipeline throughput benchmarks |
| **CI gates** | Manual `npm run audit:all` | CI pipeline: lint → SAST → unit tests → integration tests → build → DAST → deploy to staging → E2E → promote to prod |

## 10. Estimated Effort (Rough Order)

| Phase | Scope | Effort |
|---|---|---|
| **P0 — Foundation** | Postgres migration, API gateway, TLS, CI gates, container hardening | 3–4 weeks |
| **P1 — Auth & Multi-tenancy** | SSO, RBAC, tenant isolation, configurable regions | 3–4 weeks |
| **P2 — Observability** | Structured logging, metrics, alerting, health endpoints | 2–3 weeks |
| **P3 — Reliability** | Managed scheduler, retry/DLQ, backup/restore, HA Meilisearch | 2–3 weeks |
| **P4 — Scale & Governance** | Async pipeline, data quality UI, provenance, compliance framework | 4–6 weeks |

**Total estimated: 14–20 weeks for a production-ready SaaS version.**

---

## Key Risk Items

1. **SQLite → Postgres migration.** WAL-mode assumptions, `executemany` patterns,
   connection management — all need retesting. This is the foundational change
   that everything else builds on.
2. **Frontend → API gateway refactor.** The browser currently hits Meilisearch
   directly with an embedded search key. An API layer must be inserted between them
   for auth, rate limiting, and key secrecy. This touches every search interaction.
3. **Auth integration.** Introducing SSO and RBAC into a system with no prior
   concept of users or sessions requires careful UX design (the end user is
   non-technical — the coordinator must not hit a login wall that blocks their
   workflow).
