# The English app sends no email

2026-10-28 · verified 2026-12-10 (the LeoHR side only; `leo-english-blazor` isn't in this repo)

`leo-english-blazor` has no email code at all. It reports events to LeoHR (`POST api/integrations/events`, `NotificationsController`, `Integrations` policy), and LeoHR sends every English email from a template HR can edit:

- level changed → `EnglishLevelChanged` → template `english_level_changed`;
- student added to a group → `EnglishGroupAssigned` → template `english_group_assigned`.

The payload, parameters, recipients and status codes are documented in `LeoHR.Server/README.md`, in the section "Employee events from other apps". What isn't written down there:

- The English app calls LeoHR once, after its own save, with no retry. If LeoHR is down, or the mail server is down (LeoHR then returns 503 from `ServiceUnavailableError`), that email is lost.
- The English app sends plain text, and LeoHR builds all the HTML (`NotificationsService`).
- A new English email is LeoHR work, not English app work: a value in `EmployeeEventType`, a `Send…` method in `NotificationsService`, a constant in `EmailTemplateCatalog`, and the template row seeded with raw SQL in a migration (see `AddEnglishEmailTemplates`).
- Release order: LeoHR first, then the English app. Otherwise an event type LeoHR doesn't know yet fails validation with 400.
- If a student says the email never came, search the LeoHR log for their employee id: `Employee event {EventType} for employee {EmployeeId} could not be emailed`, or `Email {TemplateId} for employee {EmployeeId} …`. Don't search by email address, and don't paste addresses into notes or tickets.

Decided in IPR-4091.
