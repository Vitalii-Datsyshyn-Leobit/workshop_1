# Employee API client caches the employee list (when the flag is on)

2026-10-27 · dev-b · verified 2026-12-10

`EmployeeApiClient.GetAllAsync` returns the whole employee list. How it's cached depends on the `EmployeeDataCache` feature flag. The flag is on in `appsettings.json`, so it's on in Production. It's off in `appsettings.Test.json` and `appsettings.Development.json`.

**Flag on (Production):**

- The list is kept in `IMemoryCache` under `employee-api:all` for `EmployeeApi:CacheExpirationMinutes` (default 60).
- A second copy goes under `employee-api:all:stale` and is kept **12 hours** after the last successful fetch. If a fetch fails and the stale copy exists, it's served with a warning in the log. With no copy at all, `GetAllAsync` throws to the caller.
- `EmployeeCacheRefresher` (a hosted service) refreshes the list every half cache lifetime, so requests normally don't wait for a fetch. A static semaphore stops concurrent refreshes.

**Flag off (Test, local dev):** no cache, no stale copy and no background refresh. The list is fetched once per request (the scoped client keeps the task), and an Employee API failure goes straight to the caller.

What follows:

- In Production, an Employee API outage shorter than about 12 hours doesn't reach users. A longer one shows up as errors. On Test, every outage shows up at once.
- Calling `GetAllAsync` several times in one request is cheap with the flag on or off. Don't pass an already fetched list through services just to save a call.
- `IEmployeeApiClient.GetByIdAsync` reads the same list and returns `null` when the fetch fails. An unknown id and an unreachable API look the same to its callers.
- `OnboardingFlowData.LoadWarningContext` and `ResolveEmployeeNames` catch a failure and show flows without warnings or names. See [Flow warnings come from one place](2026-10-27-flow-warnings.md).
