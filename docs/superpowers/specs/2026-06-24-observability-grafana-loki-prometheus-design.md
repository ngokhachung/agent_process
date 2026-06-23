# AIOS Observability (Grafana + Loki + Prometheus) — Design Spec

**Date:** 2026-06-24
**Phase:** 2 of 2 (Phase 1 = `status.aios.ai.vn` uptime, shipped — see `docs/superpowers/specs/2026-06-23-status-page-uptime-kuma-design.md`)
**Scope:** Centralized logs + metrics + dashboards + alerting for the AIOS platform, self-hosted (Grafana + Loki + Prometheus) on the existing ops VPS. Answers "where is the error / read the logs / what's slow" — which Uptime Kuma (Phase 1) cannot.
**Stack touched:** ops VPS Docker stack (extend the Phase 1 compose); `src/backend` (.NET — Serilog Loki sink + PII masking, prometheus-net metrics, custom business counters); host nginx (`/metrics` exposure); Cloudflare DNS.

---

## 1. Problem Statement

Phase 1 gives black-box uptime (up/down) but no insight into **why** something is failing. Today the backend logs only to **Console (stdout) + a rolling File** (`logs/api-.log`) with **no log volume mount** in compose — so logs are local, ephemeral, and unsearchable; reading them means SSHing into the prod host. There are **no metrics** (no request-rate / latency / error-rate signal) and **no error/latency alerting** beyond Kuma's up/down.

Goal: ship logs and metrics off the prod host into a centralized, searchable, retained store on the ops VPS, with dashboards and proactive alerting — so the team can answer "where is the error, why, and what's slow."

---

## 2. Decisions (locked in brainstorming)

| Area | Decision |
|---|---|
| Hosting | Co-locate Grafana+Loki+Prometheus on the **ops VPS** (the Phase 1 Kuma box), **upsized to ~4GB RAM**. Off the prod host so data survives a prod outage. |
| Collection | **Point solutions** (no OTel collector): logs via **Serilog → Loki sink** (app push); metrics via **prometheus-net** `/metrics` **scraped** by Prometheus. |
| Metrics scope | Built-in HTTP server + .NET runtime + health-check status **+ custom business counters**. |
| Alerting | Grafana → Slack `#aios-ops-alerts`: error-rate spike + log-error spike + **p95 latency SLO**. |
| PII | **Full PII masking** in Serilog (credentials + email/phone/IP) before logs leave the app — applies to all sinks. |
| Retention | Loki 30 days, Prometheus 30 days. |
| Directory | Rename Phase 1 `status-page/` → **`ops/`** (one stack dir for the whole ops box). |
| Traces | **Out of scope** (no Tempo/distributed tracing this phase). |

---

## 3. Architecture

```
                       [ Ops VPS — upsized ~4GB; already runs Kuma + Caddy ]
 grafana.aios.ai.vn ─► Caddy(TLS) ─► Grafana :3000 ─┬─ datasource ─► Loki :3100
 logs.aios.ai.vn    ─► Caddy(TLS + basicauth) ──────┼──────────────► Loki  (log push ingress)
                                                     └─ datasource ─► Prometheus :9090
                                                                          │ scrape (pull)
 [ Prod host: AIOS .NET API ]                                            │
   • Serilog → Loki sink ──── push (HTTPS, basicauth) ──────────────────► Loki
   • prometheus-net /metrics  ◄──── scrape (allowlisted to ops VPS IP) ──┘ Prometheus
```

- **Logs path:** the API pushes structured logs (PII already masked) to Loki at `https://logs.aios.ai.vn` (Caddy basic-auth + TLS).
- **Metrics path:** Prometheus on the ops VPS scrapes `https://aios.ai.vn/metrics`, which host nginx exposes **only to the ops VPS IP** (same allowlist pattern as the Phase 1 `/health/*` snippet).
- **Only Grafana** is user-facing (behind Grafana login). Loki/Prometheus are internal to the compose network except Loki's push ingress.

---

## 4. Ops VPS stack (extend Phase 1, rename to `ops/`)

- `git mv status-page ops` in `src/`; update README references.
- Extend `ops/docker-compose.yml` with three services + named volumes:
  - `loki` (Grafana Loki, store + push API, 30-day retention), volume `loki-data`.
  - `prometheus` (config-mounted scrape of the prod `/metrics`, 30-day retention `--storage.tsdb.retention.time=30d`), volume `prometheus-data`.
  - `grafana` (provisioned datasources + dashboards + alerting), volume `grafana-data`.
- Extend `ops/Caddyfile`:
  - `grafana.aios.ai.vn { reverse_proxy grafana:3000 }`
  - `logs.aios.ai.vn { basicauth { <user> <bcrypt-hash> }; reverse_proxy loki:3100 }`
- New config files under `ops/`:
  - `prometheus/prometheus.yml` — scrape job targeting `aios.ai.vn/metrics` over HTTPS.
  - `grafana/provisioning/datasources/*.yml` — Loki + Prometheus datasources.
  - `grafana/provisioning/dashboards/*.yml` + dashboard JSON (see §6).
  - `grafana/provisioning/alerting/*.yml` — contact point (Slack) + alert rules (see §6).
- DNS (Cloudflare): add `A grafana → <OPS_VPS_IP>` and `A logs → <OPS_VPS_IP>` (DNS-only for cert issuance).
- VPS upsize to ~4GB before deploying.

---

## 5. Backend changes (`src/backend`, with tests)

All changes are env-gated/default-off so non-configured environments are unaffected.

### 5.1 Logs → Loki + PII masking
- Add packages: `Serilog.Sinks.Grafana.Loki`, `Serilog.Enrichers.Sensitive` (or equivalent masking).
- Add a **masking enricher at the `LoggerConfiguration` level** (so it applies to Console + File + Loki alike): mask by property name (`Authorization`, `password`, `token`, `secret`, `apikey`, `Email`, `PhoneNumber`) and by regex operators (email, phone, IPv4). Result: raw PII never reaches any sink.
- Add the **Loki sink** via `appsettings.json` `Serilog.WriteTo` (the app already does `ReadFrom.Configuration`), env-gated on `Loki__Url` being set: URL, basic-auth credentials, labels `app=aios-api`, `env=${ASPNETCORE_ENVIRONMENT}`. Console + File sinks stay.
- New compose env vars on the `api` service: `Loki__Url`, `Loki__User`, `Loki__Password` (all default empty → sink off).

### 5.2 Metrics → prometheus-net
- Add package `prometheus-net.AspNetCore`.
- In `Program.cs`: `app.UseHttpMetrics()` (request rate / duration / in-flight, labeled by route + status), default runtime collectors (GC, threadpool, memory), and `app.MapMetrics("/metrics")`.
- Health-check status exposed as a gauge (prometheus-net health-check publisher or a small custom collector reading the existing checks).

### 5.3 Custom business metrics
- Central `Metrics` registry (one file) defining counters, incremented at the right handlers:
  - `aios_payments_total{provider,status}` — provider ∈ {payos,vietqr,stripe}, status ∈ {success,fail}.
  - `aios_emails_sent_total{type,status}` — type ∈ {transactional,newsletter}, status ∈ {sent,failed}.
  - `aios_signups_total` — new account registrations.
  - `aios_course_enrolls_total` — course enrollments.
- (Exact handler/file locations pinned during writing-plans.)

### 5.4 Expose `/metrics` to the ops VPS
- Add a `location = /metrics` block to `ops/nginx-health-endpoints.conf` (or a sibling), IP-allowlisted to `<OPS_VPS_IP>` + loopback, proxying to the API — identical pattern to Phase 1's `/health/*`.

### 5.5 Testing
- Unit tests: masking redacts credentials + email/phone/IP in rendered output; custom counters increment with correct labels; Loki-sink config gating (off when `Loki__Url` empty). Keep using xUnit + FluentAssertions.

---

## 6. Grafana dashboards + alerting (provisioned as code)

**Dashboards** (provisioned JSON, not hand-built):
1. **API Overview** — request rate, latency p50/p95/p99, error-rate (5xx %) by route, in-flight requests.
2. **.NET Runtime** — GC pauses/collections, heap/memory, threadpool, exceptions.
3. **Logs Explorer** — LogQL views by level / endpoint / exception; quick "errors in last 1h" panel.
4. **Business** — payments (success/fail by provider), emails sent/failed, signups, enrollments.

**Alerting** (Grafana unified alerting → Slack `#aios-ops-alerts` contact point):
1. **Error-rate spike** — 5xx ratio over a short window exceeds threshold.
2. **Log-error spike** — count of `level=Error` logs (LogQL) rises sharply.
3. **p95 latency SLO** — p95 request duration exceeds threshold (e.g. >1s over 5 min).

---

## 7. Security & Operations

- Grafana: strong admin password (vault); only Grafana is exposed (Grafana login + Caddy TLS).
- Loki push behind Caddy **basic-auth** + TLS; `/metrics` behind nginx **IP-allowlist** (ops VPS only).
- **PII masking** (§5.1) bounds what personal data ever lands in Loki; combined with internal-only access + 30-day retention.
- Backup Grafana/Prometheus/Loki config + Grafana DB alongside the existing Kuma backup cron.
- VPS resource headroom: monitor the ops box after upsize; Loki/Prometheus 30-day retention sizing reviewed at deploy.

---

## 8. Out of scope (future)

- Distributed tracing (Tempo / OpenTelemetry traces).
- OpenTelemetry collector pipeline (chose point solutions instead).
- Migrating the Phase 1 monitors (Payment/Email/Hangfire) into Kuma — Phase 2 metrics supersede that need.

---

## 9. Acceptance criteria

1. `https://grafana.aios.ai.vn` loads over valid TLS, requires login, and shows the four provisioned dashboards with live data.
2. The API pushes logs to Loki: a log line emitted on prod appears in Grafana's Logs Explorer within seconds; an entry that previously contained an email/token shows it **masked**.
3. `https://aios.ai.vn/metrics` returns Prometheus metrics from the ops VPS IP and **403** from any other IP; Prometheus shows the scrape target UP.
4. The API Overview dashboard shows request rate / p95 latency / error-rate; the Business dashboard increments when a test payment / email / signup / enrollment occurs.
5. Tripping each alert condition (error-rate, log-error spike, p95 latency) posts to Slack `#aios-ops-alerts`.
6. Backend unit tests pass, including masking + custom-counter tests.

---

## 10. Assumptions / open items (defaults — flag to change)

1. **Loki/Prometheus retention = 30 days each** (confirmed). Sizing re-checked at deploy.
2. **nginx `/metrics` exposure** written as a paste-in snippet; operator applies it (self-deploy nginx), confirms upstream port.
3. **VPS provider/upsize** chosen at deploy; one box runs Kuma + Grafana stack.
4. **Threshold values** for the three alerts are starting defaults in the spec; tuned against real traffic after first deploy.
5. Directory rename `status-page/` → `ops/` happens in `src/` as part of this phase.
