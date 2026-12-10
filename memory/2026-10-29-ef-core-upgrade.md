# Upgrade EF Core together with .NET

2026-10-29 · dev-b · verified 2026-12-10 (net10.0, EF Core 10.0.14)

When the .NET major version goes up, upgrade these to the matching major in the same change:

- `LeoHR.Server`: `Npgsql.EntityFrameworkCore.PostgreSQL`, `EFCore.NamingConventions`, `Microsoft.EntityFrameworkCore.Tools`;
- `LeoHR.Server.IntegrationTests`: `Microsoft.EntityFrameworkCore.Relational`, `Microsoft.AspNetCore.Mvc.Testing`.

Keep `Tools` and the test project's `Relational` on the same version as the EF Core that restore resolves (10.0.14 now). The Npgsql provider and NamingConventions have their own patch numbers (10.0.3, 10.0.1), so for those only the major has to match.

Why: when the C# version gets ahead of EF Core, queries break at run time, with no build warning. C# 14 binds `array.Contains(x)` to `MemoryExtensions.Contains(ReadOnlySpan<T>, T)`, and EF Core 9 can't translate it. That gave 500s on Test on 22–23 Oct (`GET /api/integrations/activities`, adding activities to a promotion) until IPR-4093 moved us to EF Core 10.

On EF Core 10, arrays in `Contains` are fine (e.g. `integrationCategories.Contains(a.Category)` in `EmployeeActivityData`). Don't bring back the array-to-list workaround from before the upgrade. It was reverted.
