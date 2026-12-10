# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

LeoHR is an internal web app for HR staff (employee records, promotions, onboarding, activities).
**Frontend:** Angular 21 (`leohr.client/`). **Backend:** ASP.NET Core Web API, .NET 10 / C# 14 (`LeoHR.Server/`).
The user base is tiny — a single company's HR team. **Don't over-engineer:** no high-load caching, no
premature abstraction. Simple, readable code wins.

## Commands

### Full stack (local dev)

```bash
docker-compose up -d          # Postgres (5432) + pgAdmin (8080) for the LeoHR DB
```

Then either open `LeoHR.slnx` in Visual Studio and press F5 (starts backend + Angular dev server + browser),
or run the two sides manually:

```bash
cd LeoHR.Server && dotnet run --launch-profile Test    # backend on https://localhost:7019
cd leohr.client && npm start                            # frontend on https://localhost:5002
```

The Angular dev server proxies `/api` to the backend and the token/userinfo/JWKS calls to the identity server
(`src/proxy.conf.js`). Run alone (no backend env vars) it proxies `/api` to the deployed test API.

### Backend (`LeoHR.Server/`)

```bash
dotnet build LeoHR.Server/LeoHR.Server.csproj
dotnet format LeoHR.Server/LeoHR.Server.csproj --verify-no-changes --severity warn   # CI enforces this
dotnet ef migrations add <Name> --project LeoHR.Server                               # EF is design-time via LeoHrDbContextFactory
```

Migrations are applied automatically on startup (`db.Database.MigrateAsync()` in `Program.cs`), which also
seeds reference data via `LeoHrSeeder`. `<TreatWarningsAsErrors>`-style analysis is on
(`CodeAnalysisTreatWarningsAsErrors`, `EnforceCodeStyleInBuild`) — a warning fails the build.

### Frontend (`leohr.client/`)

```bash
npm install                       # CI uses: npm ci --legacy-peer-deps
npm run lint                      # angular-eslint; template prefer-control-flow is an ERROR
npm run format:check              # prettier (npm run format to fix)
npm run build                     # prod build; add -- --configuration=test for the Test build
npm test                          # Angular @angular/build:unit-test runner — NOTE: there are currently no *.spec.ts files
```

A husky `pre-commit` hook runs `lint-staged` (prettier + `eslint --fix` on staged files).

### Tests

```bash
dotnet test LeoHR.Server.IntegrationTests    # xUnit + WebApplicationFactory + Testcontainers Postgres: needs Docker running
```

`LeoHR.Server.IntegrationTests/Infrastructure/` fakes the Employee API, SMTP and auth (`TestAuthHandler`).
`e2e/` holds Playwright tests against the deployed Test environment (see `e2e/README.md`). There are no
frontend unit tests yet. When a ticket says "no tests needed", build and format still must pass.

## Business context

`docs/business-features.md` explains each feature in HR's terms: what the entities mean, their lifecycle,
the rules the services enforce, and who may do what. **Read the section for a feature before changing it**,
and update it in the same change when you add or change a business rule, endpoint or access level.

## Big-picture architecture

### Data sources

| Source | What | Access |
|---|---|---|
| `LeoHrDbContext` | PostgreSQL (local Docker in dev): LeoHR's own data | read/write, `UseSnakeCaseNamingConvention`, EF migrations |
| Employee API (`Shared/Employees/IEmployeeApiClient`, `IEmployeeLookup`) | the employee directory: names, positions, managers, levels, active flag | read-only HTTP client, cached while the `EmployeeDataCache` flag is on |

There is no `TimeTrackingDbContext` any more; the Employee API replaced it. Employee ids stored in LeoHR tables are
Employee API ids.

Enum columns use `HasConversion<string>()`, so adding a new enum value (e.g. a Technology track) needs no
migration — see `LeoHR.Server/README.md`.

`LeoHrDbContext.SaveChangesAsync` auto-populates audit fields for entities inheriting `BaseAuditableEntity`
(`CreatedAt/CreatedById/UpdatedAt/UpdatedBy`) — never set these by hand.

### Config & secrets

`appsettings.{Environment}.json` is committed (logging, identity authority, the local LeoHR connection string).
`secrets.{Environment}.json` is **gitignored** and holds the Employee API client secret and SMTP credentials; it is loaded by
`Program.cs` and, at design time, by `LeoHrDbContextFactory`. Copy `secrets.template.json` to
`secrets.Test.json` / `secrets.Production.json`. Environments: **Test** (local dev and the test server) and
**Production**.

### Auth

OIDC against Leobit IdentityServer (`test.identity.leobit.co` / `identity.leobit.co`). Client uses
`angular-oauth2-oidc`; server uses JwtBearer (`AddLeoHRAuthentication`). Policies live in
`Shared/Extensions/Authentication/Policies.cs` (with `ClaimsPrincipalExtensions.cs`). Access comes from two claims,
`LeoHRManage` and `LeoHROnboarding`, whose value is a level: `1` Read, `2` Write, `3` ReadWrite (= admin).

| Policy | Who passes | Ticket wording |
|---|---|---|
| `Default` | any signed-in user with a `sub` (employees too) | "any user", "employee" |
| `ManageRead` / `Manage` / `ManageAdmin` | `LeoHRManage` any level / Write or ReadWrite / ReadWrite | "HR", "HR admin" |
| `OnboardingTasks` | `LeoHROnboarding` any level, or anyone with an onboarding task assigned | "assignee" |
| `OnboardingWrite` | `LeoHROnboarding` Write or ReadWrite | "onboarding HR" |
| `OnboardingAdmin` | `LeoHROnboarding` ReadWrite | "onboarding admin" |
| `Integrations` | other apps with scope `leohr.integrations` | "other apps" |

A controller sets the slice's baseline policy; an action that needs more adds its own
`[Authorize(Policy = nameof(Policies.X))]`. Both must pass, so an action can only narrow access, never widen it.
"Same access as endpoint X" means copy X's controller **and** action attributes, `[FeatureGate]` included.
Per-record checks (own promotion, management line, own task) live in the service and return `ForbiddenError`.

### Backend — Vertical Slice Architecture

One folder per feature under `Features/`, one service per feature (methods, not handler classes), thin
controllers, DTO validation via `DataAnnotations`. Slices never reference each other — see rule 3 below
and `LeoHR.Server/README.md`.

Errors use the **FluentResults** Results pattern (rule 6 below): services return `Result`/`Result<T>` with an
error from `Shared/Results/Errors/` (`NotFoundError` → 404, `ForbiddenError` → 403, `BusinessRuleError` → 400,
`DuplicateResourceError` → 409), and controllers call `.ToActionResult()` from `Shared/Extensions/ResultExtensions.cs`.

### Frontend structure

- **NgModule-based**, not standalone (`angular.json` schematics set `standalone: false`; components declare
  `standalone: false` explicitly). This overrides the "standalone always" guidance in the
  `angular21-best-practices` skill — do **not** convert this project to standalone components.
- Feature folders under `src/app/<feature>/` with `components/`, `services/`, `models/`, and a
  `<feature>.module.ts` + `<feature>-routing.module.ts`. App-wide singletons in `src/app/core/`
  (auth, guards, strategies). Reusable UI in `src/app/shared/`.
- Modern Angular idioms still apply: `inject()`, `signal()`/`computed()`, `ChangeDetectionStrategy.OnPush`,
  `takeUntilDestroyed`, RxJS streams over imperative component code, and built-in control flow
  (`@if`/`@for`/`@switch`/`@empty`) — `*ngIf`/`*ngFor` are lint errors and `CommonModule` should not be imported.
- Signal-based component APIs: `input()`, `output()`, `model()` instead of `@Input()`/`@Output()`/`@Input() set`;
  `computed()` for derived state, `effect()` only when a side effect is unavoidable.
- Another feature module's service is called only to read; changes go through the owning feature.
- Styling: Tailwind v4 utilities directly in templates; colors as CSS variables in `:root` (`styles.css`);
  component CSS only when unavoidable, scoped to the file that uses it.

### Deployment (GitLab CI, `.gitlab-ci.yml`)

`develop` → build + deploy to Test (automatic). `master` → build + deploy to Production (manual gate).
`dotnet publish` runs the Angular build itself (via the `.esproj` project reference) and emits the SPA into
`wwwroot/`, so a single ASP.NET process serves both the SPA and `/api`, reverse-proxied by Nginx on EC2.
CI fails the build on `dotnet format --verify-no-changes`.

---

# LeoHR — Architecture Rules

Backend follows **Vertical Slice Architecture (VSA)** with plain controllers and **one service per feature**. No MediatR, no FluentValidation (use `DataAnnotations`), no CQRS, no per-use-case handler classes, no repository pattern.

See `LeoHR.Server/README.md` for the full guide and rationale.

## Folder layout

```
LeoHR.Server/
  Features/<FeatureName>/        ← one folder per business feature
    <FeatureName>Controller.cs    ← thin controller, one action per use case
    I<FeatureName>Service.cs      ← service interface
    <FeatureName>Service.cs       ← service impl, many methods
    Dto/                          ← feature-specific DTOs
  Shared/                         ← everything cross-feature: shared services (DbContexts, auth, email, toggles) AND passive types (DTOs, enums, constants)
  Models/Entities/                ← EF Core entities (shared across slices)
  Program.cs
```

## Rules

1. **One feature = one folder** under `Features/`: controller, `I<Feature>Service`, `<Feature>Service`, `Dto/`. A new use case is a new method on that service, not a new class.
2. **Thin controllers:** one action = one service call, no business logic. Validate DTOs with `DataAnnotations`.
3. **Slices never reference each other** — not directly, and not through a `Shared/` interface resolved to another slice's main service.
   - Read another slice's tables straight from `LeoHrDbContext` (`.AsNoTracking()` unless attached to an entity you save).
   - Write only your own entities. A write to another slice goes through a `Shared/` interface on a dedicated `<Purpose>Service` in the owning slice (e.g. `IPromotionActivities` → `PromotionActivitiesService`); wrap both saves in a transaction when they must land together.
   - Fix a violation in the MR that meets it.
4. **`Shared/`** holds cross-cutting infra (DbContexts, email, auth, Employee API) and types used by 2+ slices. Entities live in `Models/Entities/`.
5. **Register in `Program.cs`** as `AddScoped<IXxx, XxxService>()`. Never forward a `Shared/` interface with `GetRequiredService<…Service>()`.
6. **Results, not exceptions:** services return `Result`/`Result<T>`; controllers call `.ToActionResult()`.
7. **Audited entities inherit `BaseAuditableEntity`**; never set its fields by hand.
8. **Comments:** one line for a non-obvious *why*. Never describe UI behaviour.
9. **HR-editable seed data** goes in raw SQL in a migration's `Up()`, not `HasData` (a later seed change overwrites HR's edits). `HasData` is only for read-only lists.
10. **A calendar day is `DateOnly`, a moment is UTC `DateTime`.** Return a date the way the entity stores it.
    - Calendar days (a flow's start date, a task's due date, a KE's requested or evaluation date, a birthday) are `DateOnly` → `"2026-11-19"`. The client compares and shows them as `yyyy-MM-dd` text and never turns them into a JS `Date` in a time zone. Sent as a UTC timestamp, a calendar day can show up as the day before.
    - Moments (`CreatedAt`, `UpdatedAt`, `StartedAt`, `DoneAt`, `CompletedAt`) are `DateTime` in UTC (ISO 8601 with `Z`); the client converts them to local time for display.
11. **"Today" is HR's date, not the server's.** The server runs in UTC, so near midnight its date differs from HR's. An endpoint whose answer depends on today (overdue, due today, starting soon) takes `[FromQuery, BindRequired] DateOnly today`, and the client sends its local date as `yyyy-MM-dd` (`new Date().toLocaleDateString('sv-SE')`). Don't use `DateTime.UtcNow` for a user-facing "today" in new code. (`OnboardingTaskFilterModel.Today` falls back to the UTC date, and some older checks use `DateTime.UtcNow`. Don't copy either.)
12. **Page only lists that keep growing.** Promotions, employees and onboarding tasks grow without bound: they take a filter model derived from `BaseFilterModel` (`PageNumber`, `PageSize`) `[FromQuery]` and return `PagedResult<T>` (`Shared/Models/Filter/`). A list that stays small by its nature returns a plain `List<T>` (a JSON array), with no paging or wrapper. Examples are a type's flows (a few dozen at most), the evaluations that are overdue right now, flows starting this week, and lookups/candidates.
13. **Lists have an explicit order.** Sort as the ticket says, then by `Id` as a tiebreaker so the order is stable. An empty result is `[]`, not 404. An unknown parent id (`/types/{id}/flows`) is a `NotFoundError` → 404.
14. **Names:** an employee's name comes from the Employee API: call `IEmployeeLookup.GetNamesByIdsAsync` once for the whole list, never once per row. The new hire on an onboarding flow isn't an employee yet, so their name is `OnboardingFlowEntity.FullName`.

## Definition of done for a backend change

- `dotnet build LeoHR.Server/LeoHR.Server.csproj` passes with no warnings (warnings fail the build).
- `dotnet format LeoHR.Server/LeoHR.Server.csproj --verify-no-changes --severity warn` passes. Run `dotnet format` without `--verify-no-changes` to fix it.
- If the change adds or changes a rule, endpoint or access level, `docs/business-features.md` is updated too.
- Building `LeoHR.Server` runs `npm install` in `leohr.client/` (through the `.esproj` reference). That can rewrite
  `leohr.client/package-lock.json` and leave a stray `leohr.client/obj\Debug/` folder. Revert both unless the change
  is about client dependencies.
