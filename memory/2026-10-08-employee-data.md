# Employee data is personal data

2026-10-08 · dev-a · verified 2026-12-10

LeoHR holds employee records, promotions, activities and onboarding data. Under GDPR that is personal data.

- Don't log names or email addresses, and don't put them in log messages or in error responses sent to anyone who couldn't already see that person. Log the Employee API id instead (`{EmployeeId}`), as `EmailService` and `NotificationsService` do.
- Treat logging, exports and new endpoints as sensitive.
- Only the roles that need the data should see it. Flag any change that widens who can, such as a weaker `[Authorize]` policy or a new `Integrations` endpoint.

Known exception, don't copy it: `SmtpHttpClient.SendAsync` logs the recipient addresses when a send fails (`Failed to send email to {Recipients}…`). That's why the deploy job in `.gitlab-ci.yml` prints only log lines written after the restart.
