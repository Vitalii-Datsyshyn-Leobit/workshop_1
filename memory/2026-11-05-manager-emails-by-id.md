# Manager emails find managers by Employee API id, not by name

2026-11-05 · dev-c, dev-a · verified 2026-12-10 · merges the 2026-11-05 and 2026-11-08 notes

The Employee API returns `managerId` and `hrManagerId`. It matches the manager's name to an employee itself, and leaves the id empty when the name is ambiguous, so LeoHR has no "exactly one match" check of its own. LeoHR works with the ids only (IPR-4126):

- `ManagerId` / `HrManagerId` go `EmployeeJson` → `ApiEmployee` → `EmployeeRef`.
- `EmailService.ResolveRecipient` resolves `HrManager` and `ProjectManager` with `FindActive(id)`. That calls `IEmployeeLookup.GetByIdAsync`, which returns **active people only**. `HrManagersManager` and `ProjectManagersManager` take one more step up through the manager's own `ManagerId`.
- No id, or a manager who has left, means that role is unresolved. The email goes out without them and logs `Email {TemplateId} for employee {EmployeeId} is sent without {Role}: no active person found`. If no To recipient is left, the send fails with `BusinessRuleError` (400).
- The name lookups `GetEmailsByFullNamesAsync`, `GetActiveByFullNameAsync` and `FindSingleEmailByName` are gone. Manager names are kept only for display, the HR filter on Employees, history, and the promotion's `HrManager` snapshot.

Don't mix up the two `GetByIdAsync` methods. `IEmployeeLookup.GetByIdAsync` drops leavers. `IEmployeeApiClient.GetByIdAsync` reads the full list, former employees included. A screen that must show leavers (history, names on old records) uses `IEmployeeLookup.GetNamesByIdsAsync` or `GetActiveFlagsByIdAsync`, which keep them. Don't loosen `GetByIdAsync` for that, or emails start going to people who have left.

Known gap, accepted for now: a renamed manager is still missed. The HR spreadsheet keeps the old name, so the Employee API can't match it and leaves the id empty.

`LeoHR.Server/README.md` ("Employee events from other apps") still says an HR manager who "matches several active employees by name" is skipped. That wording dates from before IPR-4126.
