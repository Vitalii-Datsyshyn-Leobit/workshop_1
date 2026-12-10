# Flow warnings come from one place

2026-10-27 · verified 2026-12-10

Every place that says "this flow needs attention" uses `FlowWarnings.Build(flow, isCompleted, context)` with the context from `OnboardingFlowData.LoadWarningContext()`:

- the flows list and the flow detail (`warnings` on `OnboardingFlowDto`, via `OnboardingFlowMapper`);
- the banner and row icons on the Flows page, which the client works out from the same `warnings` (`needsReview` in `onboarding-page.component.ts`);
- the count in Settings → Flow Responsible Person (`flowsWithWarningsCount`), through `IOnboardingFlowWarnings.CountFlowsWithWarningsAsync`. That's a `Shared/Onboarding/` interface implemented by `OnboardingFlowWarningsService`, so `OnboardingSettings` doesn't reference the flows slice.

Don't count warnings with a separate query. The Settings line used to, skipped one warning kind, and showed a different number from the Flows banner (IPR-4047, IPR-4077).

`Build` returns no warnings for a completed flow, and for every flow when the employee directory can't be read. In that case the banner and the Settings count both show 0, not an error. See [Employee API client caches the employee list](2026-10-27-employee-api-client.md).
