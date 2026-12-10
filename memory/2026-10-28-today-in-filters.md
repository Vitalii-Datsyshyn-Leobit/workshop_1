# "Today" in server filters comes from the browser

2026-10-28 · dev-c · verified 2026-12-10

When the server filters or counts by a date relative to today (Overdue, Due today), the client sends its local date as `today=yyyy-MM-dd`. The only place that does it so far is the onboarding Tasks page: `my-tasks-page.component.ts` sends it, and it lands in `OnboardingTaskFilterModel.Today`.

Why: the status pills on each row are computed in the browser from the local date. With the server's UTC date, the Overdue tab and its counts disagree with the pills between 00:00 and 02:00 Kyiv time (03:00 in summer).

Rejected: using the server's UTC date, like the rest of the server. It's simpler, but visibly wrong for a few hours a day.

- `OnboardingTaskQueries.TodayFor` falls back to the UTC date when `today` is missing, so a client that forgets it gets wrong counts and no error. In a new endpoint, make `today` required (`[FromQuery, BindRequired] DateOnly today`).
- Checks that still use the server's UTC date have the same gap between 00:00 and 02:00 Kyiv time. The "not in the future" checks (`EmployeeActivityRules.ValidateAccomplishedOn`, `EmployeeActivitiesService.UpdatePlannedDate`) reject today's local date as a future date. The "not in the past" checks on a knowledge evaluation's requested date (`KnowledgeEvaluationsService`) accept yesterday's.
