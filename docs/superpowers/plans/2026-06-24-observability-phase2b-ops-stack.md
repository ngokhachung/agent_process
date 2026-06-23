# Observability Phase 2B — Ops Stack + Deploy Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stand up the Grafana + Loki + Prometheus stack on the existing ops VPS (co-located with Uptime Kuma), wired to scrape the API `/metrics` and receive its logs, with provisioned datasources, dashboards, and Slack alerting — plus the host nginx `/metrics` exposure and a deploy runbook.

**Architecture:** Extend the Phase 1 ops-box Docker stack (rename `status-page/` → `ops/`) with `loki`, `prometheus`, `grafana` services behind the existing Caddy. Caddy serves `grafana.aios.ai.vn` (login) and `logs.aios.ai.vn` (Loki push, basic-auth). Prometheus scrapes `https://aios.ai.vn/metrics` (host nginx exposes it, IP-allowlisted to the ops VPS). Grafana is provisioned as code (datasources, dashboards, alerting → Slack `#aios-ops-alerts`).

**Tech Stack:** Docker Compose, Grafana Loki 3.x, Prometheus 2.x, Grafana 11.x, Caddy 2; host nginx; Cloudflare DNS.

**Source spec:** `docs/superpowers/specs/2026-06-24-observability-grafana-loki-prometheus-design.md` (§4, §6, §7). Consumes Phase 2A's `/metrics` endpoint + Serilog Loki sink config (`Loki:Url`/`Loki:User`/`Loki:Password`).

## Global Constraints

- **Repo / branch:** All changes in the nested **`src/`** repo. Create a worktree from **`src` `master`** (which contains Phase 1's `status-page/`). The Phase 2A branch need not be merged first — 2B only touches infra files + host nginx; they meet at deploy time.
- **Rename:** `status-page/` → `ops/` via `git mv` (preserve history); update internal references.
- **Domains (verbatim):** Grafana at `grafana.aios.ai.vn`; Loki push ingress at `logs.aios.ai.vn`; metrics scraped from `https://aios.ai.vn/metrics`. Alerts → Slack `#aios-ops-alerts`.
- **Retention:** Loki 30 days, Prometheus 30 days.
- **Security:** Grafana behind its own login; Loki push behind Caddy basic-auth; `/metrics` IP-allowlisted to the ops VPS (reuse the Phase 1 `/health/*` nginx pattern). Loki/Prometheus not otherwise publicly exposed.
- **Co-located** on the ops VPS (upsize to ~4GB before deploy). Survives a prod outage (off the prod host).
- Config files validated with `docker compose config`; Grafana provisioning may need bounded adjustment to the installed Grafana version — keep the same datasources/dashboards/alert intent. No backend code in this plan.

---

## File Structure

| File | Action | Responsibility |
|---|---|---|
| `status-page/` → `ops/` | rename | One stack dir for the whole ops box |
| `ops/docker-compose.yml` | modify | Add `loki`, `prometheus`, `grafana` services + volumes |
| `ops/Caddyfile` | modify | Add `grafana.aios.ai.vn` + `logs.aios.ai.vn` (basic-auth) sites |
| `ops/loki/loki-config.yaml` | create | Loki single-binary, filesystem, 30-day retention |
| `ops/prometheus/prometheus.yml` | create | Scrape `aios.ai.vn/metrics` over HTTPS |
| `ops/grafana/provisioning/datasources/datasources.yml` | create | Loki + Prometheus datasources |
| `ops/grafana/provisioning/dashboards/dashboards.yml` | create | Dashboard provider (loads JSON from a folder) |
| `ops/grafana/provisioning/dashboards/json/aios-overview.json` | create | API + business dashboard |
| `ops/grafana/provisioning/alerting/alerting.yml` | create | Slack contact point + 3 alert rules |
| `ops/nginx-health-endpoints.conf` | modify | Add `location = /metrics` (IP-allowlist) |
| `ops/README.md` | modify | Phase 2 deploy + acceptance runbook |

---

## Task 1: Rename `status-page/` → `ops/`

**Files:** rename the directory; fix internal references.

- [ ] **Step 1: Rename via git**

```
git -C "<WORKTREE>" mv status-page ops
```

- [ ] **Step 2: Fix internal references**

Search and update any text references to `status-page` inside the moved files:
Run: `grep -rn "status-page" "<WORKTREE>/ops"`
Update the matches in `ops/README.md` (and any other file) from `status-page/` to `ops/`. Do not change unrelated content.

- [ ] **Step 3: Validate compose still parses**

Run: `docker compose -f "<WORKTREE>/ops/docker-compose.yml" config`
Expected: prints resolved config, no error.

- [ ] **Step 4: Commit**

```
git -C "<WORKTREE>" add -A ops
git -C "<WORKTREE>" commit -m "refactor(ops): rename status-page/ to ops/"
```

---

## Task 2: Add Loki + Prometheus + Grafana to the compose stack

**Files:**
- Modify: `ops/docker-compose.yml`
- Modify: `ops/Caddyfile`
- Create: `ops/loki/loki-config.yaml`
- Create: `ops/prometheus/prometheus.yml`

- [ ] **Step 1: Loki config**

Create `ops/loki/loki-config.yaml`:

```yaml
auth_enabled: false
server:
  http_listen_port: 3100
common:
  instance_addr: 127.0.0.1
  path_prefix: /loki
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory
schema_config:
  configs:
    - from: 2024-01-01
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h
limits_config:
  retention_period: 720h   # 30 days
  reject_old_samples: false
compactor:
  working_directory: /loki/compactor
  retention_enabled: true
  delete_request_store: filesystem
```

- [ ] **Step 2: Prometheus config**

Create `ops/prometheus/prometheus.yml`:

```yaml
global:
  scrape_interval: 30s
scrape_configs:
  - job_name: aios-api
    scheme: https
    metrics_path: /metrics
    static_configs:
      - targets: ['aios.ai.vn']
```

- [ ] **Step 3: Extend the compose file**

Replace `ops/docker-compose.yml` with (Phase 1 services kept, three added):

```yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:1
    container_name: uptime-kuma
    restart: unless-stopped
    volumes:
      - kuma-data:/app/data
    expose:
      - "3001"

  loki:
    image: grafana/loki:3.1.1
    container_name: loki
    restart: unless-stopped
    command: -config.file=/etc/loki/loki-config.yaml
    volumes:
      - ./loki/loki-config.yaml:/etc/loki/loki-config.yaml:ro
      - loki-data:/loki
    expose:
      - "3100"

  prometheus:
    image: prom/prometheus:v2.54.1
    container_name: prometheus
    restart: unless-stopped
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.retention.time=30d
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus
    expose:
      - "9090"

  grafana:
    image: grafana/grafana:11.2.0
    container_name: grafana
    restart: unless-stopped
    environment:
      GF_SECURITY_ADMIN_PASSWORD: ${GF_ADMIN_PASSWORD:-changeme}
      GF_SERVER_ROOT_URL: https://grafana.aios.ai.vn
      GF_USERS_ALLOW_SIGN_UP: "false"
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
    depends_on:
      - loki
      - prometheus
    expose:
      - "3000"

  caddy:
    image: caddy:2
    container_name: status-caddy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy-data:/data
      - caddy-config:/config
    depends_on:
      - uptime-kuma
      - grafana
      - loki

volumes:
  kuma-data:
  loki-data:
  prometheus-data:
  grafana-data:
  caddy-data:
  caddy-config:
```

- [ ] **Step 4: Extend the Caddyfile**

Replace `ops/Caddyfile` with:

```
{
    email hello@aios.ai.vn
}

status.aios.ai.vn {
    reverse_proxy uptime-kuma:3001
}

grafana.aios.ai.vn {
    reverse_proxy grafana:3000
}

logs.aios.ai.vn {
    basicauth {
        loki_push REPLACE_WITH_BCRYPT_HASH
    }
    reverse_proxy loki:3100
}
```
(The `REPLACE_WITH_BCRYPT_HASH` is generated at deploy with `caddy hash-password`; the username `loki_push` is what the API's `Loki:User` must match. Documented in the runbook — leave the literal placeholder here.)

- [ ] **Step 5: Validate**

Run: `docker compose -f "<WORKTREE>/ops/docker-compose.yml" config`
Expected: resolved config, no error.

- [ ] **Step 6: Commit**

```
git -C "<WORKTREE>" add ops/docker-compose.yml ops/Caddyfile ops/loki/loki-config.yaml ops/prometheus/prometheus.yml
git -C "<WORKTREE>" commit -m "feat(ops): add Loki + Prometheus + Grafana services and Caddy routes"
```

---

## Task 3: Grafana provisioning (datasources, dashboard, alerting)

**Files:**
- Create: `ops/grafana/provisioning/datasources/datasources.yml`
- Create: `ops/grafana/provisioning/dashboards/dashboards.yml`
- Create: `ops/grafana/provisioning/dashboards/json/aios-overview.json`
- Create: `ops/grafana/provisioning/alerting/alerting.yml`

- [ ] **Step 1: Datasources**

Create `ops/grafana/provisioning/datasources/datasources.yml`:

```yaml
apiVersion: 1
datasources:
  - name: Prometheus
    uid: prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
  - name: Loki
    uid: loki
    type: loki
    access: proxy
    url: http://loki:3100
```

- [ ] **Step 2: Dashboard provider**

Create `ops/grafana/provisioning/dashboards/dashboards.yml`:

```yaml
apiVersion: 1
providers:
  - name: aios
    type: file
    options:
      path: /etc/grafana/provisioning/dashboards/json
      foldersFromFilesStructure: false
```

- [ ] **Step 3: Overview dashboard JSON**

Create `ops/grafana/provisioning/dashboards/json/aios-overview.json` — an API + business dashboard. Use this concrete starting dashboard (panels use the `prometheus` datasource uid; queries assume prometheus-net's `http_request_duration_seconds` + the custom `aios_*` counters):

```json
{
  "title": "AIOS Overview",
  "uid": "aios-overview",
  "schemaVersion": 39,
  "version": 1,
  "time": { "from": "now-6h", "to": "now" },
  "panels": [
    {
      "type": "timeseries", "title": "Request rate (req/s) by status",
      "gridPos": { "h": 8, "w": 12, "x": 0, "y": 0 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "targets": [ { "expr": "sum by (code) (rate(http_request_duration_seconds_count[5m]))", "legendFormat": "{{code}}" } ]
    },
    {
      "type": "timeseries", "title": "p95 latency (s)",
      "gridPos": { "h": 8, "w": 12, "x": 12, "y": 0 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "targets": [ { "expr": "histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))", "legendFormat": "p95" } ]
    },
    {
      "type": "timeseries", "title": "5xx error rate",
      "gridPos": { "h": 8, "w": 12, "x": 0, "y": 8 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "targets": [ { "expr": "sum(rate(http_request_duration_seconds_count{code=~\"5..\"}[5m])) / sum(rate(http_request_duration_seconds_count[5m]))", "legendFormat": "5xx ratio" } ]
    },
    {
      "type": "timeseries", "title": "Business events (rate)",
      "gridPos": { "h": 8, "w": 12, "x": 12, "y": 8 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "targets": [
        { "expr": "sum(rate(aios_payments_total[15m]))", "legendFormat": "payments" },
        { "expr": "sum(rate(aios_signups_total[15m]))", "legendFormat": "signups" },
        { "expr": "sum(rate(aios_course_enrolls_total[15m]))", "legendFormat": "enrolls" },
        { "expr": "sum(rate(aios_emails_sent_total[15m]))", "legendFormat": "emails" }
      ]
    },
    {
      "type": "logs", "title": "Error logs (Loki)",
      "gridPos": { "h": 8, "w": 24, "x": 0, "y": 16 },
      "datasource": { "type": "loki", "uid": "loki" },
      "targets": [ { "expr": "{app=\"aios-api\"} |= \"Error\"" } ]
    }
  ]
}
```
(If the installed prometheus-net version names the HTTP histogram differently, fix the metric name in the four `http_request_duration_seconds*` queries after the first scrape — check `/metrics` output. Bounded adjustment; keep the panels.)

- [ ] **Step 4: Alerting (Slack contact point + 3 rules)**

Create `ops/grafana/provisioning/alerting/alerting.yml`. This provisions a Slack contact point and three rules (error-rate, log-error spike, p95 SLO). Grafana unified-alerting provisioning format is version-sensitive — author it for the installed Grafana 11.x and validate at deploy:

```yaml
apiVersion: 1
contactPoints:
  - orgId: 1
    name: slack-ops
    receivers:
      - uid: slack-ops-webhook
        type: slack
        settings:
          url: ${SLACK_WEBHOOK_URL}
          title: '{{ template "default.title" . }}'
policies:
  - orgId: 1
    receiver: slack-ops
    group_by: ['alertname']
groups:
  - orgId: 1
    name: aios-observability
    folder: AIOS
    interval: 1m
    rules:
      - uid: err-rate-5xx
        title: API 5xx error-rate high
        condition: C
        data:
          - refId: A
            datasourceUid: prometheus
            model:
              expr: sum(rate(http_request_duration_seconds_count{code=~"5.."}[5m])) / sum(rate(http_request_duration_seconds_count[5m]))
              instant: true
          - refId: C
            datasourceUid: __expr__
            model: { type: threshold, expression: A, conditions: [ { evaluator: { type: gt, params: [0.05] } } ] }
        for: 5m
        labels: { severity: critical }
      - uid: log-error-spike
        title: Error-log spike
        condition: C
        data:
          - refId: A
            datasourceUid: loki
            model:
              expr: sum(count_over_time({app="aios-api"} |= "Error" [5m]))
              instant: true
          - refId: C
            datasourceUid: __expr__
            model: { type: threshold, expression: A, conditions: [ { evaluator: { type: gt, params: [50] } } ] }
        for: 5m
        labels: { severity: warning }
      - uid: p95-latency-slo
        title: p95 latency SLO breach
        condition: C
        data:
          - refId: A
            datasourceUid: prometheus
            model:
              expr: histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
              instant: true
          - refId: C
            datasourceUid: __expr__
            model: { type: threshold, expression: A, conditions: [ { evaluator: { type: gt, params: [1] } } ] }
        for: 5m
        labels: { severity: warning }
```
(Thresholds 0.05 / 50 / 1s are starting defaults — tune after first traffic. If Grafana 11.x rejects any field, adjust to the version's provisioning schema while keeping the three rules + Slack contact point + the same expressions/thresholds. Document adjustments.)

- [ ] **Step 5: Validate YAML/JSON parse**

Run: `docker run --rm -v "<WORKTREE>/ops/grafana:/g" mikefarah/yq e '.' /g/provisioning/alerting/alerting.yml > /dev/null && echo OK` (or any YAML linter available), and confirm `aios-overview.json` is valid JSON: `python -c "import json,sys; json.load(open(sys.argv[1]))" "<WORKTREE>/ops/grafana/provisioning/dashboards/json/aios-overview.json" && echo JSON-OK`.
Expected: both OK.

- [ ] **Step 6: Commit**

```
git -C "<WORKTREE>" add ops/grafana
git -C "<WORKTREE>" commit -m "feat(ops): provision Grafana datasources, dashboard, and Slack alerting"
```

---

## Task 4: Host nginx `/metrics` exposure

**Files:**
- Modify: `ops/nginx-health-endpoints.conf`

- [ ] **Step 1: Append the `/metrics` block**

Add to `ops/nginx-health-endpoints.conf` (same allowlist pattern as the `/health/*` blocks):

```nginx
# Prometheus metrics — only the ops VPS (Prometheus) may scrape these.
location = /metrics {
    allow <OPS_VPS_IP>;
    allow 127.0.0.1;
    deny all;
    proxy_pass http://127.0.0.1:5000/metrics;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

- [ ] **Step 2: Commit**

```
git -C "<WORKTREE>" add ops/nginx-health-endpoints.conf
git -C "<WORKTREE>" commit -m "feat(ops): expose /metrics to the ops VPS via host nginx allowlist"
```

---

## Task 5: Deploy + configure runbook (operator)

**Files:**
- Modify: `ops/README.md`

- [ ] **Step 1: Add the Phase 2 deploy section to `ops/README.md`**

Append:

```markdown
## Phase 2 — Observability (Grafana + Loki + Prometheus)

### Prereqs
- Upsize the ops VPS to ~4GB RAM.
- Phase 2A deployed on prod (the API exposes `/metrics` and supports `Loki:Url`).

### DNS (Cloudflare, DNS-only for cert issuance)
- `A grafana -> <OPS_VPS_IP>`
- `A logs    -> <OPS_VPS_IP>`

### Secrets / env on the ops VPS
- `GF_ADMIN_PASSWORD` — strong Grafana admin password (vault).
- `SLACK_WEBHOOK_URL` — the `#aios-ops-alerts` webhook (for Grafana alerting).
- Loki push basic-auth: generate `caddy hash-password` and paste the hash into the Caddyfile `logs.aios.ai.vn` block (username `loki_push`).

### Deploy
- `docker compose up -d` on the ops VPS.
- Verify TLS: `curl -I https://grafana.aios.ai.vn` (200, valid cert); `curl -I https://logs.aios.ai.vn` (401 without auth).

### Prod host
- Paste the `/metrics` block from `nginx-health-endpoints.conf` into the `aios.ai.vn` server block; set `<OPS_VPS_IP>`; `nginx -t && systemctl reload nginx`.
- Set the API env (prod): `Loki__Url=https://logs.aios.ai.vn`, `Loki__User=loki_push`, `Loki__Password=<the basic-auth password>`. Redeploy the API.

### Verify (acceptance)
1. `https://grafana.aios.ai.vn` → login works; the "AIOS Overview" dashboard shows data.
2. Prometheus target `aios-api` is UP (Grafana Explore / Prometheus): `up{job="aios-api"} == 1`.
3. From the ops VPS `curl https://aios.ai.vn/metrics` returns metrics; from elsewhere → 403.
4. A log emitted on prod appears in the Loki "Error logs" panel; a line that contained an email/token shows it masked.
5. Trip each alert (error-rate, log spike, p95) → posts to Slack `#aios-ops-alerts`.

### Backup
- Add the `grafana-data`, `prometheus-data`, `loki-data` volumes (config + dashboards at minimum) to the existing ops backup cron.
```

- [ ] **Step 2: Execute the runbook on real infra and record acceptance results** (operator — needs the VPS/DNS/Slack/prod-host access).

- [ ] **Step 3: Commit the runbook**

```
git -C "<WORKTREE>" add ops/README.md
git -C "<WORKTREE>" commit -m "docs(ops): add Phase 2 observability deploy runbook"
```

---

## Self-Review

**Spec coverage (spec §4, §6, §7):**
- §4 ops stack extend + rename `ops/` + DNS + retention → Task 1, 2, 5. ✅
- §6 Grafana dashboards + alerting (error-rate, log-spike, p95 SLO → Slack) → Task 3. ✅ (HTTP/runtime community dashboards can be imported later; the provisioned overview covers the core signals.)
- §5.4 nginx `/metrics` exposure → Task 4. ✅
- §7 security (Grafana login, Loki basic-auth, `/metrics` allowlist, backup) → Tasks 2, 4, 5. ✅
- Logs push from the API is Phase 2A config (`Loki:Url`) set at deploy (runbook §prod host). ✅

**Placeholder scan:** `<WORKTREE>`, `<OPS_VPS_IP>`, `REPLACE_WITH_BCRYPT_HASH`, `${GF_ADMIN_PASSWORD}`, `${SLACK_WEBHOOK_URL}` are deliberate deploy-time values, documented in the runbook — not plan gaps. The two "adjust to installed version" notes (prometheus-net histogram name; Grafana 11.x alert schema) are bounded fallbacks with explicit intent preserved.

**Type/consistency:** Caddy targets (`grafana:3000`, `loki:3100`) match the compose service names + exposed ports. Datasource URLs (`http://prometheus:9090`, `http://loki:3100`) match compose services. Dashboard/alert queries use the same metric names across panels and rules. Loki label `app="aios-api"` matches the Phase 2A sink label.

---

## Execution Handoff

Two execution options:
1. **Subagent-Driven (recommended)** — fresh subagent per task; Tasks 1-4 are config-file creation/validation, Task 5 step 2 is operator deploy.
2. **Inline Execution** — in-session with checkpoints.

All file changes commit inside a `src/` worktree from `master`. Task 5 step 2 (real deploy + acceptance) requires VPS/DNS/Slack/prod-host access — the operator runs it. Best sequenced after Phase 2A is merged + deployed (so `/metrics` and the Loki sink exist to wire against).
