# Observability Phase 2A — Backend Instrumentation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Instrument the AIOS .NET API to emit centralized logs (Serilog → Loki, with full PII masking) and Prometheus metrics (HTTP + runtime + custom business counters), all env-gated/off until the Phase 2B ops stack exists.

**Architecture:** Add a Loki sink + a sensitive-data masking enricher to the existing Serilog pipeline (masking applies to all sinks). Add `prometheus-net.AspNetCore` for HTTP/runtime metrics on a `/metrics` endpoint. Introduce an `IBusinessMetrics` abstraction (Application interface, prometheus-net implementation in Infrastructure) and call it at four business events (payment, email, signup, enrollment).

**Tech Stack:** .NET 8, Serilog (existing), `Serilog.Sinks.Grafana.Loki`, `Serilog.Enrichers.Sensitive`, `prometheus-net` + `prometheus-net.AspNetCore`; xUnit + FluentAssertions + Moq (existing).

**Source spec:** `docs/superpowers/specs/2026-06-24-observability-grafana-loki-prometheus-design.md` (§5). Phase 2B (ops stack, /metrics nginx exposure, Grafana, deploy) is a separate plan.

## Global Constraints

- **Repo / branch:** All changes in the nested **`src/`** repo. Create a fresh worktree from **`src` `master`** (which already contains the merged Phase 1): the controller creates it before Task 1; the working dir equals the plan's `src/` root (so `src/backend/...` ⇒ `backend/...`). Do not reuse the `db-backup-cron` branch.
- **Everything is env-gated / default-off.** The Loki sink only activates when `Loki:Url` is non-empty. `/metrics` and business counters are always registered but harmless without a scraper. No behavior change for un-configured environments.
- **PII masking applies to ALL sinks** (Console + File + Loki) — configure it at the `LoggerConfiguration` level, not per-sink. Mask credentials (`Authorization`, `password`, `token`, `secret`, `apikey`) and PII (email, phone, IPv4) — by property name and by message regex.
- **Custom metric names/labels (verbatim):** `aios_payments_total{provider,status}`, `aios_emails_sent_total{type,status}`, `aios_signups_total`, `aios_course_enrolls_total`.
- **Do not change** existing Console/File sinks or the `/health/*` endpoints (Phase 1).
- TDD for testable units. Frequent commits. YAGNI: no traces, no OTel.
- `dotnet` 10.x builds the net8.0 projects. No `.sln`; target projects directly.

---

## File Structure

| File | Action | Responsibility |
|---|---|---|
| `backend/src/AiosAcademy.Api/AiosAcademy.Api.csproj` | modify | Add Loki sink, masking enricher, prometheus-net.AspNetCore packages |
| `backend/src/AiosAcademy.Infrastructure/AiosAcademy.Infrastructure.csproj` | modify | Add `prometheus-net` package |
| `backend/src/AiosAcademy.Api/Program.cs` | modify | Wire masking + Loki sink into Serilog; `UseHttpMetrics`/`MapMetrics`/runtime collectors |
| `backend/src/AiosAcademy.Api/appsettings.json` | modify | Loki config block (empty defaults) |
| `backend/src/AiosAcademy.Application/Common/Interfaces/IBusinessMetrics.cs` | create | Abstraction for business counters (no Prometheus dependency) |
| `backend/src/AiosAcademy.Infrastructure/Observability/PrometheusBusinessMetrics.cs` | create | prometheus-net implementation of `IBusinessMetrics` |
| `backend/src/AiosAcademy.Infrastructure/DependencyInjection.cs` | modify | Register `IBusinessMetrics` |
| `backend/src/AiosAcademy.Application/Payments/Commands/FulfillOrder/FulfillOrderCommand.cs` | modify | `PaymentRecorded(provider, success)` |
| `backend/src/AiosAcademy.Infrastructure/Email/ResendEmailSender.cs` | modify | `EmailSent(type, success)` |
| `backend/src/AiosAcademy.Application/Auth/Commands/Register/RegisterHandler.cs` | modify | `SignupRecorded()` |
| `backend/src/AiosAcademy.Application/Courses/Commands/EnrollCourse/EnrollCourseCommand.cs` | modify | `CourseEnrolled()` |
| `backend/tests/AiosAcademy.UnitTests/Observability/*` | create | Tests for masking + business metrics + handler wiring |

---

## Task 1: IBusinessMetrics abstraction + Prometheus implementation (TDD)

**Files:**
- Create: `backend/src/AiosAcademy.Application/Common/Interfaces/IBusinessMetrics.cs`
- Create: `backend/src/AiosAcademy.Infrastructure/Observability/PrometheusBusinessMetrics.cs`
- Modify: `backend/src/AiosAcademy.Infrastructure/AiosAcademy.Infrastructure.csproj`
- Modify: `backend/src/AiosAcademy.Infrastructure/DependencyInjection.cs`
- Test: `backend/tests/AiosAcademy.UnitTests/Observability/PrometheusBusinessMetricsTests.cs`

**Interfaces:**
- Produces: `interface IBusinessMetrics { void PaymentRecorded(string provider, bool success); void EmailSent(string type, bool success); void SignupRecorded(); void CourseEnrolled(); }` — consumed by Tasks 4-5.

- [ ] **Step 1: Define the interface**

Create `backend/src/AiosAcademy.Application/Common/Interfaces/IBusinessMetrics.cs`:

```csharp
namespace AiosAcademy.Application.Common.Interfaces;

public interface IBusinessMetrics
{
    void PaymentRecorded(string provider, bool success);
    void EmailSent(string type, bool success);
    void SignupRecorded();
    void CourseEnrolled();
}
```

- [ ] **Step 2: Add prometheus-net to Infrastructure**

In `backend/src/AiosAcademy.Infrastructure/AiosAcademy.Infrastructure.csproj`, add inside the existing `<ItemGroup>` of PackageReferences:

```xml
<PackageReference Include="prometheus-net" Version="8.2.1" />
```
(If 8.2.1 fails to restore, use the latest 8.x — note the version chosen.)

- [ ] **Step 3: Write the failing test**

Create `backend/tests/AiosAcademy.UnitTests/Observability/PrometheusBusinessMetricsTests.cs`:

```csharp
using AiosAcademy.Infrastructure.Observability;
using FluentAssertions;
using Prometheus;
using Xunit;

namespace AiosAcademy.UnitTests.Observability;

public class PrometheusBusinessMetricsTests
{
    [Fact]
    public void PaymentRecorded_IncrementsCounterForProviderAndStatus()
    {
        var registry = Metrics.NewCustomRegistry();
        var sut = new PrometheusBusinessMetrics(registry);

        sut.PaymentRecorded("stripe", success: true);
        sut.PaymentRecorded("stripe", success: true);
        sut.PaymentRecorded("payos", success: false);

        var factory = Metrics.WithCustomRegistry(registry);
        factory.CreateCounter("aios_payments_total", "", "provider", "status")
            .WithLabels("stripe", "success").Value.Should().Be(2);
        factory.CreateCounter("aios_payments_total", "", "provider", "status")
            .WithLabels("payos", "fail").Value.Should().Be(1);
    }

    [Fact]
    public void Signup_And_Enroll_Increment()
    {
        var registry = Metrics.NewCustomRegistry();
        var sut = new PrometheusBusinessMetrics(registry);

        sut.SignupRecorded();
        sut.CourseEnrolled();

        var factory = Metrics.WithCustomRegistry(registry);
        factory.CreateCounter("aios_signups_total", "").Value.Should().Be(1);
        factory.CreateCounter("aios_course_enrolls_total", "").Value.Should().Be(1);
    }
}
```

- [ ] **Step 4: Run test — expect FAIL (type missing)**

Run: `dotnet test "backend/tests/AiosAcademy.UnitTests" --filter "FullyQualifiedName~PrometheusBusinessMetricsTests"`
Expected: compile failure (`PrometheusBusinessMetrics` not found).

- [ ] **Step 5: Implement**

Create `backend/src/AiosAcademy.Infrastructure/Observability/PrometheusBusinessMetrics.cs`:

```csharp
using AiosAcademy.Application.Common.Interfaces;
using Prometheus;

namespace AiosAcademy.Infrastructure.Observability;

public class PrometheusBusinessMetrics : IBusinessMetrics
{
    private readonly Counter _payments;
    private readonly Counter _emails;
    private readonly Counter _signups;
    private readonly Counter _enrolls;

    public PrometheusBusinessMetrics(CollectorRegistry registry)
    {
        var factory = Metrics.WithCustomRegistry(registry);
        _payments = factory.CreateCounter("aios_payments_total",
            "Payments recorded", "provider", "status");
        _emails = factory.CreateCounter("aios_emails_sent_total",
            "Emails sent", "type", "status");
        _signups = factory.CreateCounter("aios_signups_total", "Account signups");
        _enrolls = factory.CreateCounter("aios_course_enrolls_total", "Course enrollments");
    }

    public void PaymentRecorded(string provider, bool success) =>
        _payments.WithLabels(provider, success ? "success" : "fail").Inc();

    public void EmailSent(string type, bool success) =>
        _emails.WithLabels(type, success ? "sent" : "failed").Inc();

    public void SignupRecorded() => _signups.Inc();

    public void CourseEnrolled() => _enrolls.Inc();
}
```

- [ ] **Step 6: Run test — expect PASS**

Run: `dotnet test "backend/tests/AiosAcademy.UnitTests" --filter "FullyQualifiedName~PrometheusBusinessMetricsTests"`
Expected: PASS (2 tests).

- [ ] **Step 7: Register in DI (use the default global registry in production)**

In `backend/src/AiosAcademy.Infrastructure/DependencyInjection.cs`, register the service so production uses the default Prometheus registry that `/metrics` scrapes:

```csharp
services.AddSingleton<IBusinessMetrics>(_ =>
    new PrometheusBusinessMetrics(Prometheus.Metrics.DefaultRegistry));
```
(Place it alongside the other `services.Add...` registrations in this file.)

- [ ] **Step 8: Build + full suite + commit**

Run: `dotnet test "backend/tests/AiosAcademy.UnitTests"` → all pass.
```
git -C "<WORKTREE>" add backend/src/AiosAcademy.Application/Common/Interfaces/IBusinessMetrics.cs backend/src/AiosAcademy.Infrastructure/Observability/PrometheusBusinessMetrics.cs backend/src/AiosAcademy.Infrastructure/AiosAcademy.Infrastructure.csproj backend/src/AiosAcademy.Infrastructure/DependencyInjection.cs backend/tests/AiosAcademy.UnitTests/Observability/PrometheusBusinessMetricsTests.cs
git -C "<WORKTREE>" commit -m "feat(metrics): add IBusinessMetrics + prometheus-net implementation"
```

---

## Task 2: Wire IBusinessMetrics into the four business events (TDD with mocks)

**Files:**
- Modify: `backend/src/AiosAcademy.Application/Payments/Commands/FulfillOrder/FulfillOrderCommand.cs`
- Modify: `backend/src/AiosAcademy.Infrastructure/Email/ResendEmailSender.cs`
- Modify: `backend/src/AiosAcademy.Application/Auth/Commands/Register/RegisterHandler.cs`
- Modify: `backend/src/AiosAcademy.Application/Courses/Commands/EnrollCourse/EnrollCourseCommand.cs`
- Test: extend the existing handler tests (or add `*MetricsTests`) under `backend/tests/AiosAcademy.UnitTests`

**Interfaces:**
- Consumes: `IBusinessMetrics` from Task 1.

> **Implementer note:** open each target file first to read its constructor and the exact success/failure point. Inject `IBusinessMetrics` via the constructor (these handlers already use constructor DI). Add **one** metrics call at the decisive point:
> - `FulfillOrderCommand` handler — after the order is marked `Paid` (success path) call `PaymentRecorded(provider, true)`; on the failure/exception path call `PaymentRecorded(provider, false)`. Source `provider` from the order/command (payos/vietqr/stripe).
> - `ResendEmailSender` — after a send returns success call `EmailSent(type, true)`, on failure `EmailSent(type, false)`. Use the email type already available (transactional/newsletter); if not distinguishable, pass `"transactional"`.
> - `RegisterHandler` — after the user is persisted, call `SignupRecorded()`.
> - `EnrollCourseCommand` handler — after enrollment is persisted, call `CourseEnrolled()`.

- [ ] **Step 1: Write a failing test per wiring (use Moq to verify the call)**

For each handler, add a test that runs the handler's success path with a `Mock<IBusinessMetrics>` and asserts the expected method was invoked. Example for signup (`backend/tests/AiosAcademy.UnitTests/Observability/SignupMetricsTests.cs`) — mirror the existing `RegisterHandler` test setup for its other dependencies:

```csharp
// Arrange the RegisterHandler exactly as the existing RegisterHandler tests do,
// plus: var metrics = new Mock<IBusinessMetrics>(); (pass into the constructor)
// Act: await handler.Handle(validRegisterCommand, default);
// Assert:
metrics.Verify(m => m.SignupRecorded(), Times.Once);
```

Write the analogous test for enroll (`CourseEnrolled`), payment (`PaymentRecorded("…", true)`), and email (`EmailSent("transactional", true)`), each modeled on that handler/service's existing tests.

- [ ] **Step 2: Run the new tests — expect FAIL (constructor arity / no call)**

Run: `dotnet test "backend/tests/AiosAcademy.UnitTests" --filter "FullyQualifiedName~MetricsTests"`
Expected: FAIL (constructor does not accept `IBusinessMetrics`, or `Verify` fails).

- [ ] **Step 3: Implement the four injections + calls**

Edit each of the four files: add an `IBusinessMetrics` constructor parameter + field, and the single metrics call at the decisive point described in the implementer note. Update any existing tests that construct these handlers to pass a metrics instance (use `Mock.Of<IBusinessMetrics>()` where they don't assert on it).

- [ ] **Step 4: Run the new tests + full suite — expect PASS**

Run: `dotnet test "backend/tests/AiosAcademy.UnitTests"`
Expected: all pass (new metrics tests + every existing test still green).

- [ ] **Step 5: Commit**

```
git -C "<WORKTREE>" add backend/src/AiosAcademy.Application/Payments/Commands/FulfillOrder/FulfillOrderCommand.cs backend/src/AiosAcademy.Infrastructure/Email/ResendEmailSender.cs backend/src/AiosAcademy.Application/Auth/Commands/Register/RegisterHandler.cs backend/src/AiosAcademy.Application/Courses/Commands/EnrollCourse/EnrollCourseCommand.cs backend/tests/AiosAcademy.UnitTests/Observability/
git -C "<WORKTREE>" commit -m "feat(metrics): record payment/email/signup/enroll business events"
```

---

## Task 3: Prometheus HTTP + runtime metrics endpoint

**Files:**
- Modify: `backend/src/AiosAcademy.Api/AiosAcademy.Api.csproj`
- Modify: `backend/src/AiosAcademy.Api/Program.cs`

- [ ] **Step 1: Add the package**

In `backend/src/AiosAcademy.Api/AiosAcademy.Api.csproj` PackageReferences add:

```xml
<PackageReference Include="prometheus-net.AspNetCore" Version="8.2.1" />
```

- [ ] **Step 2: Wire HTTP metrics + endpoint + runtime collectors**

In `Program.cs`, add `using Prometheus;` and, in the middleware pipeline (after `app.UseRouting()` if present, before `app.MapControllers()`), add:

```csharp
app.UseHttpMetrics();   // request count/duration/in-flight, labeled by route + status
```
After `app.MapControllers();` add:
```csharp
app.MapMetrics();       // exposes GET /metrics from the default registry
```
Runtime collectors (GC/threadpool/memory) are auto-started by prometheus-net's default `DotNetStats`; no extra code needed.

- [ ] **Step 3: Build + run the suite**

Run: `dotnet build "backend/src/AiosAcademy.Api"` then `dotnet test "backend/tests/AiosAcademy.UnitTests"`
Expected: build succeeds; all tests pass. (Endpoint behavior is verified live in Phase 2B acceptance — no WebApplicationFactory here.)

- [ ] **Step 4: Commit**

```
git -C "<WORKTREE>" add backend/src/AiosAcademy.Api/AiosAcademy.Api.csproj backend/src/AiosAcademy.Api/Program.cs
git -C "<WORKTREE>" commit -m "feat(metrics): expose /metrics with HTTP + runtime metrics"
```

---

## Task 4: Serilog → Loki sink + full PII masking (TDD for masking)

**Files:**
- Modify: `backend/src/AiosAcademy.Api/AiosAcademy.Api.csproj`
- Modify: `backend/src/AiosAcademy.Api/Program.cs`
- Modify: `backend/src/AiosAcademy.Api/appsettings.json`
- Test: `backend/tests/AiosAcademy.UnitTests/Observability/SensitiveMaskingTests.cs`

- [ ] **Step 1: Add packages**

In `backend/src/AiosAcademy.Api/AiosAcademy.Api.csproj` PackageReferences add:

```xml
<PackageReference Include="Serilog.Sinks.Grafana.Loki" Version="8.3.0" />
<PackageReference Include="Serilog.Enrichers.Sensitive" Version="1.7.3" />
```
(If a version fails to restore, use the latest compatible with Serilog 8 — note the version.)

- [ ] **Step 2: Write the failing masking test**

Create `backend/tests/AiosAcademy.UnitTests/Observability/SensitiveMaskingTests.cs`. It configures a logger with the SAME masking options the app will use (Step 4 extracts them into `SerilogMasking.Apply`), logs to an in-memory `StringWriter`, and asserts raw sensitive values do not appear:

```csharp
using System.IO;
using AiosAcademy.Api.Observability;
using FluentAssertions;
using Serilog;
using Xunit;

namespace AiosAcademy.UnitTests.Observability;

public class SensitiveMaskingTests
{
    [Fact]
    public void Masks_Email_And_Token_In_Output()
    {
        var sw = new StringWriter();
        var logger = SerilogMasking.Apply(new LoggerConfiguration())
            .WriteTo.TextWriter(sw, outputTemplate: "{Message}{Properties}{NewLine}")
            .CreateLogger();

        logger.Information("login {Email} {Authorization}",
            "alice@example.com", "Bearer secrettoken123");
        logger.Dispose();

        var output = sw.ToString();
        output.Should().NotContain("alice@example.com");
        output.Should().NotContain("secrettoken123");
    }
}
```

- [ ] **Step 3: Run — expect FAIL (`SerilogMasking` missing)**

Run: `dotnet test "backend/tests/AiosAcademy.UnitTests" --filter "FullyQualifiedName~SensitiveMaskingTests"`
Expected: compile failure.

- [ ] **Step 4: Implement the masking config helper**

Create `backend/src/AiosAcademy.Api/Observability/SerilogMasking.cs`:

```csharp
using Serilog;
using Serilog.Enrichers.Sensitive;

namespace AiosAcademy.Api.Observability;

public static class SerilogMasking
{
    // Applies sensitive-data masking to ALL sinks. Masks credential property
    // names and PII (email/phone/IPv4) in the rendered message.
    public static LoggerConfiguration Apply(LoggerConfiguration cfg) =>
        cfg.Enrich.WithSensitiveDataMasking(options =>
        {
            options.MaskValue = "***";
            options.MaskProperties.AddRange(new[]
            {
                "Authorization", "password", "Password", "token", "Token",
                "secret", "Secret", "apikey", "ApiKey", "Email", "PhoneNumber"
            });
            options.MaskingOperators = new IMaskingOperator[]
            {
                new EmailAddressMaskingOperator(),
                // phone (VN-ish) and IPv4
                new RegexMaskingOperator(@"\b(?:\+?84|0)\d{8,10}\b"),
                new RegexMaskingOperator(@"\b\d{1,3}(?:\.\d{1,3}){3}\b"),
            };
        });
}
```
(If the installed `Serilog.Enrichers.Sensitive` version exposes these option names differently, adjust to the version's API while keeping the same masked fields/patterns, and update the test accordingly. Document any adjustment.)

- [ ] **Step 5: Run — expect PASS**

Run: `dotnet test "backend/tests/AiosAcademy.UnitTests" --filter "FullyQualifiedName~SensitiveMaskingTests"`
Expected: PASS.

- [ ] **Step 6: Wire masking + Loki sink into the app's Serilog pipeline**

In `Program.cs`, the host logger is built via `builder.Host.UseSerilog((context, services, configuration) => configuration.ReadFrom.Configuration(...).ReadFrom.Services(...))`. Change it to apply masking and conditionally add Loki:

```csharp
builder.Host.UseSerilog((context, services, configuration) =>
{
    configuration.ReadFrom.Configuration(context.Configuration)
                 .ReadFrom.Services(services);
    AiosAcademy.Api.Observability.SerilogMasking.Apply(configuration);

    var lokiUrl = context.Configuration["Loki:Url"];
    if (!string.IsNullOrWhiteSpace(lokiUrl))
    {
        var labels = new[]
        {
            new Serilog.Sinks.Grafana.Loki.LokiLabel { Key = "app", Value = "aios-api" },
            new Serilog.Sinks.Grafana.Loki.LokiLabel { Key = "env",
                Value = context.HostingEnvironment.EnvironmentName },
        };
        var user = context.Configuration["Loki:User"];
        var pass = context.Configuration["Loki:Password"];
        Serilog.Sinks.Grafana.Loki.LokiCredentials? creds =
            string.IsNullOrWhiteSpace(user) ? null
            : new Serilog.Sinks.Grafana.Loki.LokiCredentials { Login = user, Password = pass };
        configuration.WriteTo.GrafanaLoki(lokiUrl, labels: labels, credentials: creds);
    }
})
```
(Adjust the `GrafanaLoki(...)` argument names to the installed sink version if needed; keep URL + labels + basic-auth behavior.)

- [ ] **Step 7: Add empty-default Loki config**

In `backend/src/AiosAcademy.Api/appsettings.json`, add a top-level block (defaults empty → sink off):

```json
"Loki": {
  "Url": "",
  "User": "",
  "Password": ""
}
```

- [ ] **Step 8: Build + full suite + commit**

Run: `dotnet build "backend/src/AiosAcademy.Api"` then `dotnet test "backend/tests/AiosAcademy.UnitTests"` → all pass.
```
git -C "<WORKTREE>" add backend/src/AiosAcademy.Api/AiosAcademy.Api.csproj backend/src/AiosAcademy.Api/Program.cs backend/src/AiosAcademy.Api/appsettings.json backend/src/AiosAcademy.Api/Observability/SerilogMasking.cs backend/tests/AiosAcademy.UnitTests/Observability/SensitiveMaskingTests.cs
git -C "<WORKTREE>" commit -m "feat(logs): add PII masking + env-gated Serilog Loki sink"
```

---

## Self-Review

**Spec coverage (spec §5):**
- §5.1 Loki sink + PII masking (all sinks, env-gated) → Task 4. ✅
- §5.2 prometheus-net HTTP + runtime + `/metrics` → Task 3. ✅ (health-check gauge: deferred to 2B Grafana via existing `/health` — noted below.)
- §5.3 custom business counters + central registry → Task 1; wiring → Task 2. ✅
- §5.4 nginx `/metrics` exposure → **Phase 2B** (host config), not here. ✅
- §5.5 tests (masking, counters, gating) → Tasks 1, 2, 4. ✅

**Gap noted:** spec §5.2 mentions a health-check status gauge. The four `/health` checks are already scrapeable indirectly; a dedicated gauge is low value and deferred to 2B (Grafana can alert off the Phase-1 `/health` Kuma signal). Not blocking 2A.

**Placeholder scan:** `<WORKTREE>` is the controller-provided worktree path (filled at dispatch). Version "adjust if restore fails" notes are bounded, explicit fallbacks, not placeholders. No TODO/TBD in code steps.

**Type consistency:** `IBusinessMetrics` signature identical in Task 1 (definition) and Task 2 (consumption). Counter names/labels match the Global Constraints verbatim. `SerilogMasking.Apply(LoggerConfiguration)` defined in Task 4 Step 4 and used in Task 4 Step 2 test + Step 6 wiring identically.

---

## Execution Handoff

Two execution options:
1. **Subagent-Driven (recommended)** — fresh subagent per task with review between. All four tasks are backend/TDD.
2. **Inline Execution** — in-session with checkpoints.

Tasks 1→4 have a natural order (1 before 2; 3 and 4 independent). All commit inside the `src/` worktree created from `master`. After 2A merges, Phase 2B (ops stack + nginx `/metrics` + Grafana + deploy) is a separate plan.
