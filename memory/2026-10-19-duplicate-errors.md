# 409 is only for duplicates

2026-10-19 · dev-b · verified 2026-12-10

Every duplicate-resource failure returns 409 on every endpoint. `ResultExtensions.DetermineStatusCode` maps `DuplicateResourceError` to `Conflict`, and the body has `errorCode: DUPLICATE_RESOURCE`. A broken business rule is `BusinessRuleError`, which is 400. (`DuplicateResourceError` lives in `Shared/Results/Errors/BusinessRuleError.cs`, not in its own file.)

- Why: IPR-4026 added a `ConflictError` just so a duplicate type name returned 409, while other duplicates returned 400. The same kind of error got different codes on different endpoints. IPR-4040 deleted `ConflictError`.
- Some rules look like duplicates but aren't, and they stay 400 with `BusinessRuleError`: `OverallActiveSubmittedOnce`, `AlreadyCompletedInLevel`, and an activity that's still required by criteria (`ActivitiesService.InUseByCriteriaMessage`).
- Don't bring back a separate conflict or in-use error class for 409.
- `LeoHR.Server.IntegrationTests/DuplicateHandlingTests.cs` checks both sides of this. Add a case there when you add a new duplicate check.
