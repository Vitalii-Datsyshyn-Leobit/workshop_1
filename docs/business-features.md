# LeoHR — business features

What each feature means to HR, the rules the backend enforces, and who may do what. Read the section for a
feature before changing it. Update it in the same change when you add or change a rule, an endpoint or an
access level. The coding conventions are in `CLAUDE.md`; this file covers the business.

LeoHR is used by one company's HR team, plus employees and their managers for their own promotions and
onboarding tasks. Paths below are relative to `LeoHR.Server/` unless they start with `leohr.client/`.

## People and access

| Who (ticket wording) | How the backend knows | Policy |
|---|---|---|
| Any signed-in user / employee | token with a `sub` | `Default` (also the fallback policy) |
| Employee's manager | Employee API `ManagerId`. The management line is the employee, their manager and their manager's manager (`Shared/Employees/ManagementLineExtensions.cs`) | checked in the service |
| HR (read) / HR / HR admin | claim `LeoHRManage` = Read / Write / ReadWrite | `ManageRead` / `Manage` / `ManageAdmin` |
| Onboarding HR / onboarding admin | claim `LeoHROnboarding` = Write / ReadWrite | `OnboardingWrite` / `OnboardingAdmin` |
| Onboarding task assignee | has a task assigned (database check) | `OnboardingTasks` |
| Other internal apps | scope `leohr.integrations` | `Integrations` |

`[OwnerOrManager]` (`Shared/Attributes/`) lets a user through when the route's `employeeId` is their own id or they
have `Manage` (`ManageRead` with `ReadOnly = true`).

## Where data comes from

- **Employees come from the Employee API** (`Shared/Employees/IEmployeeApiClient`, `IEmployeeLookup`), not from a
  local table. The list is cached while the `EmployeeDataCache` flag is on. `IEmployeeLookup` returns active
  employees only, except `GetNamesByIdsAsync` and `GetActiveFlagsByIdAsync`, which include leavers so old records
  still show a name. An employee id in LeoHR tables is an Employee API id.
- **LeoHR's own data** is in PostgreSQL (`LeoHrDbContext`). `EmployeeExtensionEntity` adds what the API doesn't
  have: the level start date and the PDP link.
- **A new hire on an onboarding flow is not an employee yet.** Their name is free text on the flow (`FullName`).

## Promotions area

### Career ladder and promotion

A promotion moves one employee from `FromRole` to `ToRole` on the Seniority × SubLevel ladder of their
**Technology** track. The track comes from the Employee API profile. Slice: `Features/Promotions`.

- **Status:** `InProgress` → `Ready` → `Sent`. "Open" means InProgress or Ready. An employee has at most one open
  promotion (unique index). Sent is final and counts as completed. Deleted promotions are soft-deleted and hidden
  by a query filter.
- **Ready is derived:** a promotion is Ready exactly when every required criterion is ticked or overridden with an HR
  comment. "Activity score" (approved points in the validity window ≥ required) and the English level are ticked
  automatically. "KE required" is ticked by a successful knowledge evaluation.
- **Create (HR):** the employee must be active, with no open promotion, and on the right track. The target level
  must be above the current one and have active criteria. A promotion that skips levels merges the criteria of
  every level in between.
- **Send (HR):** the promotion must be Ready. Send is blocked while a knowledge evaluation is Planned, if the
  KnowledgeEvaluation flag is on. Sending emails `promotion`, records the send date (`ReferenceDate`) and a snapshot
  of the HR manager, moves the employee's level start date, and opens the next level's promotion.
- **After Sent:** nothing on the promotion or its activities can change.
- **Who sees what:** `ManageRead`, or the employee's management line. Without an employee filter, non-HR users see
  only their own promotions.
- **Lists:** `GET /api/promotions` is paged and grows without limit. `pending-approvals` is a plain list.
- **Daily jobs:** `MissingPromotionsJob` soft-deletes leavers' open promotions (and stops if there are more than 10)
  and creates missing next-level promotions. `PromotionReadyEmailJob` emails `promotion_ready` once per promotion
  that has become Ready.

### Promotion criteria

These are owned by `Features/PromotionCriteria`. There is one active row per Technology + Seniority + SubLevel,
holding:

- the required months of experience and the experience text;
- the English level;
- one required activity;
- the KE requirement;
- the activity score.

Everyone can read them; only HR admins can change them. Editing is versioned by default: the old row is kept for
promotions that used it, and a new row is inserted. Adding a new Technology value needs no migration (see
`LeoHR.Server/README.md`).

### Activities and employee activities

- **Activities** (`Features/Activities`) are the catalog of things an employee can do for points. Each has a
  category, points, an optional technology, and a validity window: 6 or 12 months, once ever (OverallActive), or
  once per level (OverallInLevel). HR admins edit the catalog, and editing is versioned. An activity that active
  criteria require can't be soft-edited or deleted.
- **Employee activities** (`Features/EmployeeActivities`) are one employee's records: `Planned` → `SelfReported` →
  `Approved`.
  - The employee or their manager adds and self-reports them; only HR approves.
  - Points are frozen at approval.
  - Dates of SelfReported and Approved records can't be in the future.
  - A record joins the employee's newest promotion that isn't Sent, and is read-only once that promotion is Sent.
- **Integrations:** other apps post approved activities through `IntegrationsController` (`Integrations` policy).
  Each app sees and edits only its own records.

### Knowledge evaluations (KE)

A KE is an exam that some levels require before a promotion (`Features/KnowledgeEvaluations`). The whole
controller is behind the `KnowledgeEvaluation` feature flag.

- **Status:** `Planned` → `Successful` | `Unsuccessful`. A recorded result is final. A new request is allowed only
  after Unsuccessful.
- **Request:** only the promoted employee can request a KE, on their own promotion, and only when:
  - the promotion isn't Sent;
  - the level requires a KE;
  - no KE is Planned or Successful;
  - "KE required" isn't ticked yet.

  The requested date (`OnDate` or `AnyTimeAfter`) can't be in the past. The request emails
  `knowledge_evaluation_requested` to the promotion holder.
- **Schedule and record (HR):** HR sets who conducts the KE, the evaluation date, a link and the result. Setting
  Successful ticks "KE required" on the promotion, in the same transaction (`IPromotionKnowledgeEvaluation`).
- **Overdue:** a KE is overdue when it is still Planned, has an evaluation date, and that date is before HR's
  today. `GET /api/knowledge-evaluations/overdue?today=yyyy-MM-dd` (`Manage`) returns id, employee name and
  evaluation date, oldest first. It is a plain list: only a handful are overdue at a time.
- **Dates:** `RequestedDate` and `EvaluationDate` are calendar days (`DateOnly`).

## Employees

`Features/Employees`: HR's view of the Employee API directory (`ManageRead`; changing the PDP link needs
`Manage`). It covers the profile, the level start (the local value, falling back to the API start date) and the
career history. The history merges Employee API snapshots with Sent promotions. Search is paged.

## Onboarding area

Onboarding turns a new hire's start into a list of tasks for HR, IT, the office manager and others. The pieces
build on each other: **settings** (roles, positions) → **task templates** → **onboarding types** (sets of templates)
→ **flows** (one per new hire, created from a type) → **flow tasks**.

### Settings, roles and positions

`Features/OnboardingSettings` is a single settings row (`OnboardingWrite`). It holds:

- reminder days (7, 14 or 30);
- probation months (1, 3 or 6);
- the maximum onboarding hours.

**Responsible roles** are a fixed list in code (`Shared/Onboarding/OnboardingRoles.cs`): HR manager, HR assistant,
office manager, system administrator, accountant, English teacher. Each maps to an exact job title. HR picks a
default employee per role; only an admin may change the HR manager default.

**Responsible positions** are the job titles allowed to own a flow (admin only, at least one). Position matching is
a trimmed, case-insensitive comparison with the Employee API position.

### Task templates and milestones

`Features/OnboardingTemplates` (admin only) is the template library. A template defines:

- the title, phase and milestone;
- the responsible role;
- the due rule: an offset of 0–365 days before or after an anchor, which is the start date or the end of
  probation;
- whether it is for all hires or **optional**, with suggested levels;
- its fields: a note, a checklist, or an employee picker.

Deactivating or deleting a template first archives every type that would be left with no enabled active
template; `archive-impact` previews which ones. Milestones are seeded reference data.

### Onboarding types

`Features/OnboardingTypes` (`OnboardingWrite`): a named selection of templates, for example "Developer" or
"Sales".

- **Rules:**
  - Names are unique (case-insensitive).
  - A type needs at least one enabled, active template.
  - Archived types can't be duplicated or used for new flows.
  - There is no delete; flows keep their type.
  - The flow count on the type list is computed on each read.
- **Flows of a type:** before changing a type, HR checks which flows were created from it.
  `GET /api/onboarding/types/{id}/flows` (`OnboardingAdmin`) returns flow id, new hire's name and start date,
  newest start first. An unknown type gives 404, and a type with no flows gives `[]`. It is a plain list: a type
  has a few dozen flows at most.

### Onboarding flows

`Features/OnboardingFlows` (`OnboardingWrite`; changing the responsible person needs `OnboardingAdmin`). One flow
is one new hire's onboarding.

- **Stored:** the new hire's `FullName`, position, employment type, `StartDate`, level and type. Probation months
  and the responsible person's position are snapshots taken at creation.
- **Responsible person:** the HR person who owns the flow, as an Employee API id. They must hold an allowed position
  and can't be the new hire.
- **Create:**
  - The start date must be within a year of today.
  - The type must exist and not be archived.
  - The flow gets every enabled active "all hires" template of the type, plus the optional ones HR picks.
- **Status is computed on read, never stored:**
  - `CreatedUnresolved` when an open task has no assignee;
  - otherwise `Completed` when every task is done;
  - otherwise `Created`.

  The probation review date is the start date plus the probation months.
- **Warnings are computed on read:** the responsible person has left, their position changed or is no longer
  allowed, or a role's default employee has left. Warnings are hidden on completed flows.
- **Starting soon:** HR gets ready for hires starting in the coming week.
  `GET /api/onboarding/flows/starting-soon?today=yyyy-MM-dd` (`OnboardingAdmin`) returns flows whose start date is
  from today to today + 7 days, both included. Each row has flow id, new hire's name, start date and the
  responsible person's name (leavers included), earliest first. It is a plain list.
- **Lists:** `GET /api/onboarding/flows` and the unassigned-task lists are plain lists.

### Flow tasks

A task is a snapshot of its template, so later template edits don't change existing tasks.

- **Due date:** the anchor ± the offset. A Saturday moves to Friday and a Sunday to Monday. The date is stored and
  never recomputed.
- **Assignee at creation:** the responsible person if they hold the task's role; otherwise the role's default
  employee if they are active; otherwise unassigned.
- **Status (computed):** NotStarted → InProgress → Done, from the `StartedAt`/`DoneAt` moments.
- **Who may act** (`TaskAccess.cs`):
  - Admins see all tasks.
  - Others see their own tasks; writers also see the tasks of flows they own.
  - Only the assignee or an admin may start, complete, reopen or edit fields.
  - Any writer may fill an empty assignee; replacing one is limited to the flow owner or an admin.
- **Completing a task** requires every field filled and every checklist item ticked. A done task can't be edited
  or reassigned.
- **My tasks:** `GET /api/onboarding/tasks` (`OnboardingTasks`) is paged by flow, so one flow's tasks stay on one
  page. Its `today` decides "overdue" and "due today".
- **Activity log:** an append-only record of assignee changes, starts, field edits, checklist ticks and
  completions. It stores labels only, never field values, because those can hold personal data.

## Other features

- **Notifications** (`Features/Notifications`, `Integrations` policy): other apps post employee events to
  `POST /api/integrations/events`, and LeoHR emails them. See `LeoHR.Server/README.md` for the event types.
- **Email templates** (`Features/EmailTemplates`, `Manage`): HR edits the wording and recipients. Recipients must be
  among the template's allowed ones, To can't be empty, and To and CC can't overlap. While the email whitelist
  setting is on (the default), only whitelisted addresses receive mail.
- **App settings** (`Features/AppSettings`, `Manage`): per-user preferences, such as the default promotion holder
  and the history toggles.
- **Feature flags** (`Features/FeatureFlags`): `GET /api/features` is anonymous and exposes only
  `KnowledgeEvaluation`.

## Dates and "today" in this domain

- **Calendar days (`DateOnly`):**
  - flow `StartDate`, task `DueDate` and `ProbationReviewDate`;
  - KE `RequestedDate` and `EvaluationDate`;
  - activity `AccomplishedOn`;
  - Employee API `StartDate` and `Birthday`.
- **Moments (UTC `DateTime`):**
  - the audit fields;
  - task `StartedAt` and `DoneAt`, flow `CompletedAt`;
  - promotion `ReferenceDate` and `EmailSentAt`;
  - `ApprovedAt`, `LevelStartDate`.
- **"Today" is HR's local date**, sent by the client as `?today=yyyy-MM-dd`. It is needed for overdue
  evaluations, flows starting soon, and overdue / due-today tasks. Older validation rules ("date can't be in the
  past", "start within a year") still use the server's UTC date.
