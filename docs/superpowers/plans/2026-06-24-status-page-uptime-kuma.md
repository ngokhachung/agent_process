# status.aios.ai.vn — Uptime Status Page (Phase 1) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stand up a public uptime status page at `status.aios.ai.vn` (self-hosted Uptime Kuma on a dedicated ops VPS), backed by enriched component-level backend health checks and Slack alerting.

**Architecture:** Uptime Kuma + Caddy (auto-TLS) run in Docker on a dedicated ops VPS, separate from the production host so the status page survives a prod outage. Kuma polls `aios.ai.vn` and its `/health/*` endpoints (exposed to the ops VPS only, via host nginx IP-allowlist) and alerts Slack `#aios-ops-alerts`. The backend's `/health/ready` is enriched to report each subsystem (db, storage) as its own JSON key so the status page shows *which* component is degraded.

**Tech Stack:** Docker Compose, Uptime Kuma (`louislam/uptime-kuma:1`), Caddy 2, Cloudflare DNS; .NET 8 / ASP.NET Core health checks (xUnit + FluentAssertions for tests); host nginx.

**Source spec:** `docs/superpowers/specs/2026-06-23-status-page-uptime-kuma-design.md`

## Global Constraints

- **Repos:** This plan doc lives in the OUTER workspace repo. All *deliverables* (backend code + ops infra files) live in the nested **`src/`** repo (the AIOS app, source of truth). Run `git` for Tasks 1–4 **inside `src/`**.
- **Branch (src/):** Before Task 1, in `src/` create a fresh branch from **`master`**: `git -C src checkout master && git -C src pull && git -C src checkout -b feature/status-page-health-2026-06-24`. Do **not** build on the existing `feature/db-backup-cron-2026-06-23` branch. `src/` currently has unrelated uncommitted db-backup changes — stash or leave them; branch from a clean `master`.
- **Health endpoint paths are `/health/live` and `/health/ready`** (NOT `/api/v1/health/*`). Verbatim.
- **Production domain:** `aios.ai.vn`. Status subdomain: `status.aios.ai.vn`. Ops alert channel: Slack `#aios-ops-alerts` (`SLACK_WEBHOOK_URL`).
- **`/health/ready` JSON contract (target):** `{"status":"<Healthy|Degraded|Unhealthy>","checks":{"db":"<status>","storage":"<status>"}}`. Monitor keyword checks depend on the substrings `"db":"Healthy"` and `"storage":"Healthy"` — do not rename these keys.
- **`/health/live` is unchanged:** `{"status":"ok"}`.
- TDD for the backend helper. Frequent commits. YAGNI: do not add email/payment/hangfire checks (Phase 2).

---

## File Structure

| File | Repo | Responsibility |
|---|---|---|
| `src/backend/src/AiosAcademy.Api/Health/HealthReportJson.cs` | src | Pure helper: serialize a `HealthReport` to the ready JSON contract. Unit-testable. |
| `src/backend/tests/AiosAcademy.UnitTests/Health/HealthReportJsonTests.cs` | src | Unit tests for the helper. |
| `src/backend/src/AiosAcademy.Api/Program.cs` | src | Wire helper into `/health/ready`; rename db check name `"postgres"`→`"db"`. |
| `src/status-page/docker-compose.yml` | src | Ops VPS stack: Uptime Kuma + Caddy. |
| `src/status-page/Caddyfile` | src | Reverse proxy + auto-TLS for `status.aios.ai.vn`. |
| `src/status-page/nginx-health-endpoints.conf` | src | Snippet to paste into host nginx — exposes `/health/*` to the ops VPS only. |
| `src/status-page/README.md` | src | Deploy + Kuma-configuration runbook + acceptance checks. |

---

## Task 1: HealthReportJson helper (TDD)

**Files:**
- Create: `src/backend/src/AiosAcademy.Api/Health/HealthReportJson.cs`
- Test: `src/backend/tests/AiosAcademy.UnitTests/Health/HealthReportJsonTests.cs`

**Interfaces:**
- Produces: `public static string AiosAcademy.Api.Health.HealthReportJson.WriteReady(HealthReport report)` — returns `{"status":"<report.Status>","checks":{"<entryKey>":"<entryStatus>",...}}`. Used by Task 2.

- [ ] **Step 1: Write the failing test**

Create `src/backend/tests/AiosAcademy.UnitTests/Health/HealthReportJsonTests.cs`:

```csharp
using System;
using System.Collections.Generic;
using AiosAcademy.Api.Health;
using FluentAssertions;
using Microsoft.Extensions.Diagnostics.HealthChecks;
using Xunit;

namespace AiosAcademy.UnitTests.Health;

public class HealthReportJsonTests
{
    private static HealthReportEntry Entry(HealthStatus status) =>
        new HealthReportEntry(status, description: null, duration: TimeSpan.Zero,
            exception: null, data: null);

    [Fact]
    public void WriteReady_AllHealthy_EmitsPerComponentKeysAndOverallStatus()
    {
        var entries = new Dictionary<string, HealthReportEntry>
        {
            ["db"] = Entry(HealthStatus.Healthy),
            ["storage"] = Entry(HealthStatus.Healthy),
        };
        var report = new HealthReport(entries, HealthStatus.Healthy, TimeSpan.Zero);

        var json = HealthReportJson.WriteReady(report);

        json.Should().Contain("\"status\":\"Healthy\"");
        json.Should().Contain("\"db\":\"Healthy\"");
        json.Should().Contain("\"storage\":\"Healthy\"");
    }

    [Fact]
    public void WriteReady_DbUnhealthy_ReflectsComponentAndOverallStatus()
    {
        var entries = new Dictionary<string, HealthReportEntry>
        {
            ["db"] = Entry(HealthStatus.Unhealthy),
            ["storage"] = Entry(HealthStatus.Healthy),
        };
        var report = new HealthReport(entries, HealthStatus.Unhealthy, TimeSpan.Zero);

        var json = HealthReportJson.WriteReady(report);

        json.Should().Contain("\"status\":\"Unhealthy\"");
        json.Should().Contain("\"db\":\"Unhealthy\"");
        json.Should().Contain("\"storage\":\"Healthy\"");
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `dotnet test src/backend/AiosAcademy.sln --filter "FullyQualifiedName~HealthReportJsonTests"`
(if there is no `.sln`, target the test project: `dotnet test src/backend/tests/AiosAcademy.UnitTests`)
Expected: FAIL — compile error, `HealthReportJson` does not exist.

- [ ] **Step 3: Write minimal implementation**

Create `src/backend/src/AiosAcademy.Api/Health/HealthReportJson.cs`:

```csharp
using System.Text;
using Microsoft.Extensions.Diagnostics.HealthChecks;

namespace AiosAcademy.Api.Health;

public static class HealthReportJson
{
    // Emits {"status":"Healthy","checks":{"db":"Healthy","storage":"Healthy"}}.
    // Keys are check names and values are enum names — no user input — so manual
    // JSON assembly is safe here.
    public static string WriteReady(HealthReport report)
    {
        var sb = new StringBuilder();
        sb.Append("{\"status\":\"").Append(report.Status).Append("\",\"checks\":{");
        var first = true;
        foreach (var entry in report.Entries)
        {
            if (!first) sb.Append(',');
            first = false;
            sb.Append('"').Append(entry.Key).Append("\":\"")
              .Append(entry.Value.Status).Append('"');
        }
        sb.Append("}}");
        return sb.ToString();
    }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `dotnet test src/backend/tests/AiosAcademy.UnitTests --filter "FullyQualifiedName~HealthReportJsonTests"`
Expected: PASS (2 passed).

- [ ] **Step 5: Commit (inside src/)**

```bash
git -C src add backend/src/AiosAcademy.Api/Health/HealthReportJson.cs \
              backend/tests/AiosAcademy.UnitTests/Health/HealthReportJsonTests.cs
git -C src commit -m "feat(health): add HealthReportJson.WriteReady component serializer"
```

---

## Task 2: Wire helper into `/health/ready` + rename db check

**Files:**
- Modify: `src/backend/src/AiosAcademy.Api/Program.cs` (around `:178` and `:263-276`)

**Interfaces:**
- Consumes: `HealthReportJson.WriteReady(HealthReport)` from Task 1.

- [ ] **Step 1: Confirm nothing else depends on the `"postgres"` check name**

Run: `grep -rn '"postgres"' src/backend/src src/backend/tests`
Expected: the only match is `Program.cs:178` (`AddDbContextCheck<AppDbContext>("postgres", ...)`). If a test asserts on the name `"postgres"`, update it to `"db"` in this task.

- [ ] **Step 2: Rename the db check so the entry key matches the JSON key**

In `src/backend/src/AiosAcademy.Api/Program.cs`, change the registration (tags unchanged):

```csharp
// before
.AddDbContextCheck<AppDbContext>("postgres", tags: new[] { "db", "live", "ready" })
// after
.AddDbContextCheck<AppDbContext>("db", tags: new[] { "db", "live", "ready" })
```

- [ ] **Step 3: Add the using and replace the `/health/ready` ResponseWriter**

Add near the other `using` directives at the top of `Program.cs`:

```csharp
using AiosAcademy.Api.Health;
```

Replace the existing `/health/ready` mapping body (currently the `TryGetValue("postgres"...)` block) with:

```csharp
app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = r => r.Tags.Contains("ready"),
    ResponseWriter = async (ctx, report) =>
    {
        ctx.Response.ContentType = "application/json";
        await ctx.Response.WriteAsync(HealthReportJson.WriteReady(report));
    }
});
```

Leave `/health/live` exactly as-is (`{"status":"ok"}`).

- [ ] **Step 4: Build + run the full backend test suite**

Run: `dotnet build src/backend/src/AiosAcademy.Api` then `dotnet test src/backend/tests/AiosAcademy.UnitTests`
Expected: build succeeds; all tests pass (Task 1 tests + existing health/infrastructure tests).

- [ ] **Step 5: Manual sanity check (local, optional but recommended)**

Run the API locally (`dotnet run --project src/backend/src/AiosAcademy.Api`) and:
Run: `curl -s http://localhost:5000/health/ready`
Expected: `{"status":"Healthy","checks":{"db":"Healthy","storage":"Healthy"}}` (order of keys may vary).
Run: `curl -s http://localhost:5000/health/live`
Expected: `{"status":"ok"}`

- [ ] **Step 6: Commit (inside src/)**

```bash
git -C src add backend/src/AiosAcademy.Api/Program.cs
git -C src commit -m "feat(health): emit per-component /health/ready JSON; rename db check"
```

---

## Task 3: Ops VPS stack (docker-compose + Caddy)

**Files:**
- Create: `src/status-page/docker-compose.yml`
- Create: `src/status-page/Caddyfile`

- [ ] **Step 1: Create the Caddyfile**

`src/status-page/Caddyfile`:

```
{
    email hello@aios.ai.vn
}

status.aios.ai.vn {
    reverse_proxy uptime-kuma:3001
}
```

- [ ] **Step 2: Create the compose file**

`src/status-page/docker-compose.yml`:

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

volumes:
  kuma-data:
  caddy-data:
  caddy-config:
```

- [ ] **Step 3: Validate the compose file syntax**

Run (anywhere Docker is available): `docker compose -f src/status-page/docker-compose.yml config`
Expected: prints the resolved config with no errors. (Pure validation — does not start anything.)

- [ ] **Step 4: Commit (inside src/)**

```bash
git -C src add status-page/docker-compose.yml status-page/Caddyfile
git -C src commit -m "feat(status-page): add Uptime Kuma + Caddy compose stack"
```

---

## Task 4: nginx health-endpoint exposure snippet

**Files:**
- Create: `src/status-page/nginx-health-endpoints.conf`

- [ ] **Step 1: Create the snippet**

`src/status-page/nginx-health-endpoints.conf`:

```nginx
# Paste these into the existing aios.ai.vn server { } block on the host
# (the same block that already has `location /api/`). Replace <OPS_VPS_IP>
# with the dedicated Uptime Kuma VPS public IP, then `nginx -t && systemctl reload nginx`.
# Upstream must match the one the working `location /api/` block uses (typically 127.0.0.1:5000).

location = /health/live {
    allow <OPS_VPS_IP>;
    allow 127.0.0.1;
    deny all;
    proxy_pass http://127.0.0.1:5000/health/live;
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

- [ ] **Step 2: Commit (inside src/)**

```bash
git -C src add status-page/nginx-health-endpoints.conf
git -C src commit -m "feat(status-page): add host nginx health-endpoint exposure snippet"
```

---

## Task 5: Deploy + configure (operator runbook)

This task is operational (VPS + Kuma admin UI + DNS), not unit-testable. Write the runbook, then execute it. Verification commands are concrete.

**Files:**
- Create: `src/status-page/README.md`

- [ ] **Step 1: Write the runbook**

`src/status-page/README.md` (contents — fill the operator-specific values inline as you go):

```markdown
# status.aios.ai.vn — deploy & configure

## 0. Prerequisites
- A dedicated small VPS (different provider/region from the prod host), Ubuntu 22.04+, Docker + Compose.
- Cloudflare access to the `aios.ai.vn` zone.
- The prod host's Slack `#aios-ops-alerts` Incoming Webhook URL (`SLACK_WEBHOOK_URL`).

## 1. DNS
- Cloudflare: add `A  status  -> <OPS_VPS_IP>`, **DNS only (grey cloud)** so Let's Encrypt HTTP-01 can issue.

## 2. Deploy the stack (on the ops VPS)
- Copy `docker-compose.yml` + `Caddyfile` to the VPS (set the `email` in Caddyfile if different).
- `docker compose up -d`
- Verify TLS: `curl -I https://status.aios.ai.vn` returns 200 with a valid Let's Encrypt cert.

## 3. Expose health endpoints (on the PROD host)
- Paste `nginx-health-endpoints.conf` blocks into the `aios.ai.vn` server block; set `<OPS_VPS_IP>`.
- `nginx -t && systemctl reload nginx`
- From the ops VPS: `curl -s https://aios.ai.vn/health/ready` returns the JSON.
- From any other machine: `curl -I https://aios.ai.vn/health/ready` returns 403.

## 4. Uptime Kuma — first run
- Open https://status.aios.ai.vn, create the admin account (store the strong password in the team vault).

## 5. Notification
- Settings → Notifications → add Slack: webhook = `SLACK_WEBHOOK_URL`, channel `#aios-ops-alerts`. Test it.

## 6. Monitors (interval 60s, retries 1, timeout 10s, attach the Slack notification to each)
| Name | Type | URL | Accepted | Keyword |
|---|---|---|---|---|
| Website | HTTP(s) | https://aios.ai.vn/ | 200-299 | — |
| API | HTTP(s) - Keyword | https://aios.ai.vn/health/live | 200-299 | `"status":"ok"` |
| Database | HTTP(s) - Keyword | https://aios.ai.vn/health/ready | 200-299 | `"db":"Healthy"` |
| File Storage | HTTP(s) - Keyword | https://aios.ai.vn/health/ready | 200-299 | `"storage":"Healthy"` |

## 7. Status page
- Create status page, slug/domain `status.aios.ai.vn`, title "AIOS System Status", dark theme, AIOS logo.
- Add group "Core Platform" with the 4 monitors above. Publish.

## 8. Incident + maintenance
- Confirm you can post an incident (info/warning/danger) and schedule a maintenance window (alerts auto-pause).

## 9. Backup
- Add a daily cron on the VPS to snapshot the `kuma-data` volume off-box (e.g. tar the volume → R2/another host).
```

- [ ] **Step 2: Execute the runbook and record acceptance (spec §12)**

Work through README steps 1–9 on the real VPS/host. Capture these acceptance results:
1. `curl -I https://status.aios.ai.vn` → 200, valid TLS.
2. From ops VPS `curl -s https://aios.ai.vn/health/ready` → JSON; from elsewhere → 403.
3. `curl -s https://aios.ai.vn/health/ready` JSON has `checks.db` and `checks.storage`.
4. Simulate a dependency down in a safe env → Database monitor flips DOWN, status page reflects it, Slack alert lands in `#aios-ops-alerts`; recovery posts UP.
5. A posted incident and a scheduled maintenance window both render publicly.

- [ ] **Step 3: Commit the runbook (inside src/)**

```bash
git -C src add status-page/README.md
git -C src commit -m "docs(status-page): add deploy + Kuma configuration runbook"
```

---

## Self-Review

**Spec coverage:**
- Ops VPS + Docker (Kuma + Caddy) + DNS/TLS → Task 3 + Task 5 (runbook §1–2). ✅
- Enriched `/health/ready` per-component + test → Task 1 + Task 2. ✅
- `/health/live` unchanged → Task 2 Step 3. ✅
- nginx exposure + IP-allowlist → Task 4 + runbook §3. ✅
- 4 public monitors → runbook §6. ✅
- Public status page (group, brand, incident, maintenance) → runbook §7–8. ✅
- Slack `#aios-ops-alerts` alerting → runbook §5–6. ✅
- Backup / ops → runbook §9. ✅
- Acceptance (spec §12) → Task 5 Step 2. ✅
- Out of scope (Payment/Email/Hangfire, Grafana) → not present (correct; Phase 2). ✅

**Placeholder scan:** `<OPS_VPS_IP>` and the runbook's operator-specific values are deliberate config placeholders the operator fills at deploy time, not plan gaps. No TBD/TODO in code steps. ✅

**Type consistency:** `HealthReportJson.WriteReady(HealthReport)` defined in Task 1 and consumed identically in Task 2. JSON key `db` is guaranteed by the Task 2 check-name rename, keeping the runbook §6 keyword `"db":"Healthy"` valid. ✅

---

## Execution Handoff

Two execution options for Phase 1:

1. **Subagent-Driven (recommended)** — fresh subagent per task with review between tasks. Best for Tasks 1–2 (code/TDD); Tasks 3–5 are config/runbook.
2. **Inline Execution** — execute in this session with checkpoints.

Note: Tasks 1–4 are repo work (commit inside `src/` on `feature/status-page-health-2026-06-24`). Task 5 step 2 requires real VPS/DNS/Slack access — the operator (you) runs it.
