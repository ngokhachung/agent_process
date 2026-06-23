# status.aios.ai.vn — Uptime Status Page (Uptime Kuma) — Design Spec

**Date:** 2026-06-23
**Phase:** 1 of 2 (see §2 Decomposition)
**Scope:** Public uptime status page at `status.aios.ai.vn` (self-hosted Uptime Kuma on a dedicated VPS) + enriched backend health checks + Slack alerting. Observability (logs/metrics/traces via Grafana stack) is **Phase 2**, a separate spec/plan cycle.
**Stack touched:** new ops VPS (Docker), `src/backend` (.NET health checks — small change), host nginx config (new `location` blocks), Cloudflare DNS.

---

## 1. Problem Statement

The AIOS platform (`aios.ai.vn`) has **no public status page and no external uptime monitoring**. Today:

- There is no externally-hosted signal that tells users / the team whether the site is up. If `aios.ai.vn` goes down, nobody is alerted from an independent vantage point.
- The backend already exposes health checks (`/health/live`, `/health/ready` — see §5), but they are **not reachable publicly** (host nginx only proxies `/api/`, `/sitemap.xml`, `/robots.txt`, static, and the SPA fallback) and nothing polls them from outside.
- `/health/ready` is **coarse**: it bundles `postgres` + `storage` into one response, so a status consumer can tell "ready vs not" but not always *which* subsystem is degraded.

Goal of Phase 1: a public `status.aios.ai.vn` that monitors the platform **from an independent host**, shows component-level status (Website / API / Database / File Storage), posts incidents & maintenance windows, and alerts the team in Slack — surviving an outage of the main server.

**Explicitly NOT solved by Phase 1:** "where is the error / read the logs". Uptime Kuma is black-box (up/down + response time) and cannot read logs or pinpoint root cause. That need is the **observability** layer → Phase 2.

---

## 2. Decomposition (why two phases)

The original request ("status page") expanded during brainstorming to include "I want to know where the error is and read logs." Those are two distinct subsystems, so the work is split into independent spec → plan → implement cycles:

| Phase | Subsystem | Answers | Tooling | This spec |
|---|---|---|---|---|
| **1** | Uptime / Status | "Is it alive? Should we tell users?" | Uptime Kuma (self-host) | ✅ |
| **2** | Observability | "Where is the error, why, what do the logs say?" | Grafana + Loki + Prometheus | separate spec later |

**Phase 1 dependency note:** the enriched health checks (§5) are foundational for both phases and are delivered in Phase 1.

---

## 3. Architecture

```
   Users ───────────────────► status.aios.ai.vn   (Caddy + Let's Encrypt TLS)
                                       │   [ Ops VPS — separate from prod host ]
                                       ▼
                               ┌──────────────────┐
                               │   Uptime Kuma    │  Docker container
                               │  (SQLite volume) │
                               └────────┬─────────┘
         ┌───────────────────────────────┼────────────────────────────┐
         ▼ pull HTTPS                     ▼ pull HTTPS                  ▼ alert
   https://aios.ai.vn/          https://aios.ai.vn/health/{live,ready}   Slack
   (Website → 200)              (API / DB / Storage)                 #aios-ops-alerts
                                 nginx IP-allowlist = only Ops VPS IP
```

**Core principle:** Uptime Kuma runs on a **dedicated Ops VPS** (different provider/region from the production server). This gives a real external vantage point *and* keeps the status page alive when the production host dies — exactly when it is most needed.

---

## 4. Ops VPS, Containers, DNS/TLS

### 4.1 VPS
- Small VPS (~$4–6/mo), Ubuntu 22.04+, Docker + Docker Compose. **Different host** (ideally different provider/region) from the production server.
- Firewall: open `80`, `443`, `22` only.

### 4.2 Containers (single `docker-compose.yml` on the Ops VPS)
- `uptime-kuma` — image pinned to a major tag (e.g. `louislam/uptime-kuma:1`). Named volume `kuma-data` for the SQLite DB.
- `caddy` — reverse proxy in front of Kuma; automatic TLS (Let's Encrypt) for `status.aios.ai.vn`. Caddyfile is a few lines: reverse-proxy `status.aios.ai.vn` → `uptime-kuma:3001`.
- Kuma's admin UI is served behind Caddy and protected by Kuma's own admin password (strong).

### 4.3 DNS / TLS
- Cloudflare: add `A status.aios.ai.vn → <Ops VPS IP>`.
- Set **DNS-only (grey cloud)** initially so Let's Encrypt (HTTP-01) can issue the cert; Cloudflare proxy may be enabled later (Phase 2 / optional).

---

## 5. Backend change — enrich health checks

**File:** `src/backend/src/AiosAcademy.Api/Program.cs` (+ new `IHealthCheck` classes in `AiosAcademy.Infrastructure`).

**Current state (verified):**
- `AddHealthChecks()` registers `postgres` (`AddDbContextCheck<AppDbContext>`, tags `db,live,ready`) and `storage` (`StorageHealthCheck`, tags `storage,ready`).
- Endpoints: `app.MapHealthChecks("/health/live")` (predicate tag `live`) → `{"status":"ok"}`; `app.MapHealthChecks("/health/ready")` (predicate tag `ready`) → `{"status":"ok","db":"<status>","storage":"<status>"}`.
- Note: these are at `/health/*`, **not** under `/api/v1` (the SitemapController's `[Route("api/v1/seo")]` prefix does not apply to minimal-API health endpoints). The `current-process-workflow.md` reference to `/api/v1/health/live` is inaccurate; the real path is `/health/live`.

**Phase 1 change (kept minimal):**
- Keep `/health/live` exactly as-is (`{"status":"ok"}`, tag `live` = postgres reachability). This is monitor #2.
- Update the **`/health/ready` ResponseWriter** to emit **every registered ready-check as its own key**, so the status page can read each component independently. Target shape:

  ```json
  { "status": "Healthy", "checks": { "db": "Healthy", "storage": "Healthy" } }
  ```

  Implementation: iterate `report.Entries` (filtered to the `ready` predicate) instead of hard-coding only `postgres`/`storage`. Overall `status` = `report.Status`. The HTTP status code stays driven by the health middleware (200 healthy / 503 unhealthy), which is what Kuma's keyword + status checks rely on.

- **Out of scope for Phase 1** (defer to Phase 2, where Prometheus metrics give better signal than black-box keyword checks): adding `email` (Resend), `payment` (PayOS/Stripe), `migrations`, `hangfire` health checks. The ResponseWriter is written generically (loops over entries) so adding them later requires **no further ResponseWriter change** — just register the checks with the `ready` tag.

**Testing:** unit test asserting the enriched `/health/ready` JSON contains a `checks` object with `db` and `storage` keys and reflects degraded state correctly (mirror existing `InfrastructureServiceTests` patterns). The generic loop must not regress when only `db`+`storage` are registered.

---

## 6. Exposing health endpoints to the Ops VPS

The Ops VPS must reach `/health/live` and `/health/ready` over HTTPS. Add two `location` blocks to the **host nginx** config (the same server block that already proxies `/api/`), proxying to the API upstream, **IP-allowlisted to the Ops VPS IP** so the public never sees the raw endpoint (the public sees only the curated Kuma status page):

```nginx
# Health endpoints — only the Uptime Kuma Ops VPS may poll these.
location = /health/live {
    allow <OPS_VPS_IP>;
    allow 127.0.0.1;
    deny all;
    proxy_pass http://127.0.0.1:5000/health/live;   # match the upstream the /api/ block uses
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
location = /health/ready {
    allow <OPS_VPS_IP>;
    allow 127.0.0.1;
    deny all;
    proxy_pass http://127.0.0.1:5000/health/ready;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

- Upstream must match whatever the working `/api/` block uses (per `src/docs/seo/deployment.md`, typically `http://127.0.0.1:5000`).
- The implementation plan provides this snippet ready to paste; the operator (you) applies it to the host nginx and reloads.
- **Alternative (documented, not chosen):** Uptime Kuma "push" monitors — a cron on the prod host curls `localhost:5000/health/*` and pushes a heartbeat to Kuma. Avoids exposing endpoints but adds moving parts and loses the true-external measurement. Pull + IP-allowlist is the chosen approach.

---

## 7. Uptime Kuma monitors (Phase 1 — public)

| # | Monitor | Type | Target | UP condition | Public |
|---|---|---|---|---|---|
| 1 | Website | HTTP(s) | `https://aios.ai.vn/` | HTTP 200 | ✅ |
| 2 | API | HTTP(s) keyword | `https://aios.ai.vn/health/live` | 200 + body contains `"status":"ok"` | ✅ |
| 3 | Database (Postgres) | HTTP(s) keyword | `https://aios.ai.vn/health/ready` | body contains `"db":"Healthy"` | ✅ |
| 4 | File Storage (R2) | HTTP(s) keyword | `https://aios.ai.vn/health/ready` | body contains `"storage":"Healthy"` | ✅ |

- Settings: interval 60s, retries 1, timeout 10s.
- Payment / Email / Hangfire monitors are **deferred to Phase 2**.

---

## 8. Public status page

- Custom domain: `status.aios.ai.vn`.
- One group, **"Core Platform"**, containing monitors #1–#4.
- Branding: AIOS logo, dark theme (matches the new AI-Agent brand), title "AIOS System Status".
- Show 24h + 30d uptime % and response-time chart per monitor.
- **Incidents:** manual incident banner (info / warning / danger), pinned to the status page, with public incident history.
- **Maintenance:** scheduled maintenance windows shown publicly; alerts auto-pause during the window.
- Note: Uptime Kuma has **no native email-subscribe**; that feature was intentionally not selected. Incident + maintenance + history are native and sufficient.

---

## 9. Alerting

- Channel: Slack `#aios-ops-alerts` via Incoming Webhook (`SLACK_WEBHOOK_URL`, already provisioned for ops).
- Attach the Slack notification to all monitors.
- Alert on DOWN (after 1 retry, to dampen flapping) and on recovery (UP).
- This is separate from the backend's existing `#aios-payment-alerts` Slack integration — no overlap.

---

## 10. Security & Operations

- Daily backup of the Kuma SQLite volume (e.g. volume snapshot / `docker cp` to off-box storage).
- Pin the Kuma image tag; update on a deliberate cadence.
- Strong Kuma admin password; admin UI only reachable through Caddy on 443.
- `/health/*` IP-allowlisted to the Ops VPS (§6).

---

## 11. Out of scope (Phase 2 — separate cycle)

- Grafana + Loki + Prometheus observability stack at an internal `grafana.aios.ai.vn` behind auth.
- Serilog → Loki sink (replace/augment the current Console + File sinks); metrics instrumentation (prometheus-net / OpenTelemetry); latency/error-rate dashboards; metric-based alerting.
- Payment / Email / Hangfire monitoring (better served by Phase 2 metrics than black-box checks).
- Optional Sentry-style exception grouping (was considered; Tier 3 Grafana chosen instead).

---

## 12. Verification (Phase 1 acceptance)

1. `https://status.aios.ai.vn` loads over valid TLS and shows the "Core Platform" group with 4 monitors.
2. From the Ops VPS, `curl https://aios.ai.vn/health/live` and `.../health/ready` return 200 with the expected JSON; from any other IP they return 403.
3. Enriched `/health/ready` returns `{"status":...,"checks":{"db":...,"storage":...}}`; new unit test passes; existing health tests still pass.
4. Stopping a dependency (e.g. simulate DB down in a safe environment) flips the Database monitor to DOWN, the status page reflects it, and a Slack alert lands in `#aios-ops-alerts`; recovery posts an UP alert.
5. A manually posted incident and a scheduled maintenance window both render on the public page.

---

## 13. Assumptions / open items (defaults chosen — flag to change)

1. **nginx edit:** the implementation plan ships the ready-to-paste nginx snippet; the operator applies it to the host (you self-deploy nginx).
2. **Payment/Email/Hangfire:** deferred to Phase 2, not public in Phase 1.
3. **VPS provider:** the plan proposes options (Hetzner / DigitalOcean / Vultr); final choice made at deploy time — does not block spec/plan.
