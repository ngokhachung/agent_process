# Project State

## Current Position

**Initiative:** AIOS Status Page + Observability (status.aios.ai.vn + Grafana/Loki/Prometheus)
**Phase:** Step 9–10 done (code complete + adversarial review passed). **Awaiting: review/merge → operator deploy → UAT.**
**Status:** ✅ code complete & pushed; ⏳ pending your review/merge + real-infra deploy + UAT
**Last updated:** 2026-06-24

## Next Action (in order)

1. **Review + merge** the 3 PRs (order independent — 2A=backend, 2B=ops/ infra, no file overlap):
   - **#72** Phase 1 status page — *already merged*.
   - **#74** Phase 2A backend instrumentation (logs→Loki + PII masking, prometheus-net `/metrics`). *1 Codex fix applied (HTTP-metrics ordering).*
   - **#75** Phase 2B ops stack (Grafana+Loki+Prometheus, Caddy, alerting, runbook). *3 Codex fixes applied (project name pin, secret fail-fast, alert time ranges).*
2. **Deploy (operator — needs VPS/DNS/Slack/prod-host):** follow `src/ops/README.md` (Phase 1 + Phase 2 sections).
3. **UAT** per the checklist below. *(AI does not claim done — you verify.)*

## UAT / Deploy Checklist

Run after deploy. Sources: `src/ops/README.md` (acceptance) + the design specs.

**Status page (Phase 1):**
- [ ] `https://status.aios.ai.vn` loads (valid TLS), shows "Core Platform" group with 4 monitors (Website, API, Database, File Storage).
- [ ] From ops VPS: `curl https://aios.ai.vn/health/ready` → JSON; from any other IP → 403.
- [ ] Simulate a dependency down → Database monitor flips DOWN + Slack alert in `#aios-ops-alerts`; recovery posts UP.
- [ ] Post an incident + schedule a maintenance window → both render publicly.

**Observability (Phase 2):**
- [ ] `https://grafana.aios.ai.vn` → login works; "AIOS Overview" dashboard shows live data.
- [ ] Prometheus target `aios-api` UP (`up{job="aios-api"} == 1`); `curl https://aios.ai.vn/metrics` from ops VPS → metrics, from elsewhere → 403.
- [ ] A prod log appears in Grafana Logs panel; a line that had an email/token shows it **masked**.
- [ ] Business panels increment on a test payment / email / signup / enroll.
- [ ] Trip each alert (5xx error-rate, log-error spike, p95 latency) → posts to Slack `#aios-ops-alerts`.
- [ ] `docker compose up` aborts if `GF_ADMIN_PASSWORD` / `SLACK_WEBHOOK_URL` unset (fail-fast), and Kuma data survives the `status-page/`→`ops/` rename (project pinned `status-page`).

## PRs

| PR | Phase | State | Notes |
|---|---|---|---|
| #72 | 1 — status page | merged | Uptime Kuma + Caddy + enriched `/health/ready` |
| #74 | 2A — backend | open | `/metrics` + 4 business counters + Loki sink + PII masking; 609 tests pass; Codex fix applied |
| #75 | 2B — ops stack | open | Grafana/Loki/Prometheus + provisioning + alerting + runbook; 3 Codex fixes applied |

## Key Decisions

- Self-host on a **dedicated ops VPS** (separate from prod so status/observability survive a prod outage); upsize to ~4GB for the Grafana stack.
- Phase 2 = **point solutions** (Serilog→Loki sink + prometheus-net `/metrics` scraped), not OpenTelemetry; **no distributed tracing** this round.
- **Full PII masking** (email/phone/IP + credentials) in Serilog, all sinks. Retention 30/30 days.
- Alerts → Slack `#aios-ops-alerts`. Metrics/logs sinks **env-gated/off** until configured at deploy.
- `status-page/` renamed to `ops/`; Compose project name pinned `status-page` to preserve Phase 1 volumes.

## Open Items / Notes

- ⚠️ **C: drive is 100% full** (TMP/TEMP on C:) — caused intermittent "No space left on device" on temp pipes during this session. Git on D: still works, but free up C: before deploy/UAT to avoid build/tooling failures.
- **Follow-ups (non-blocking, from review):** payment `status="fail"` counter (FulfillOrder only sees success); `/metrics` scrape integration test; `SLACK_WEBHOOK_URL` is currently required (`:?`) — relax to optional if you want Kuma/metrics to boot without alerting; caddy `container_name` cosmetic.
- **Operator placeholders to fill at deploy:** `<OPS_VPS_IP>`, Caddy `REPLACE_WITH_BCRYPT_HASH` (`caddy hash-password`, user `loki_push`), `GF_ADMIN_PASSWORD`, `SLACK_WEBHOOK_URL`, API env `Loki__Url/User/Password`.
- **Worktrees kept** for PR iteration: `aios-observability-wt` (2A), `aios-ops-2b-wt` (2B). Clean up after the PRs merge.
- **Process docs (this repo):** specs + plans on branches `feature/status-page-uptime-2026-06-23` (Phase 1) and `feature/observability-phase2-2026-06-24` (Phase 2) — not merged to outer `main`.

## Other Tracks (historical)

- **SEO Stage 1 (paused 2026-05-23):** Nuxt-vs-SPA SEO foundation work. State/source-of-truth in `src/STATE.md` + `src/.planning/stage1-seo-2026-05-23/`. Mode B, 19 v1 REQs. Separate from this initiative.
- **Nuxt 3 SSR migration (decided 2026-06-24):** larger SEO/AEO/GEO epic — separate track.
