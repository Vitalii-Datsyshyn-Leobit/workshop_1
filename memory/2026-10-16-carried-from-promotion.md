# CarriedFromPromotionId means two different things

2026-10-16 · dev-a · verified 2026-12-10

`EmployeeActivityEntity.CarriedFromPromotionId` is set by two writers in `PromotionActivitiesService`. The code comments only describe the first:

- **Carry-over clone.** `AddCarryOverAsync` copies surplus points onto the next promotion as a new row that is always `Approved`.
- **Adopted pending activity.** `AdoptOrphanedAsync` runs when a promotion is created (`PromotionCreation.Create`). It moves the employee's `SelfReported` activities off a finished promotion onto the new one and sets the flag to the old promotion's id. Then they show as "carried" on the promotion page, because `PromotionMapper` maps `IsCarriedOver` from the flag.

What this means:

- Status tells the two apart only while the adopted activity is pending. Clones are never `Planned` or `SelfReported`. Once HR approves an adopted activity, it is `Approved` with the flag set, the same as a clone. No column tells them apart.
- `EmployeeActivityData.FindUserActivity` filters on `CarriedFromPromotionId == null`, so `EmployeeActivitiesService` treats an adopted activity as not found (404) in `GetById`, `Update`, `Approve` and `Delete`. `GetAll` hides it too, so the employee no longer sees it on their activities page. On the promotion page it still works, because `PromotionActivitiesService.ApproveAsync` doesn't filter on the flag.
- `ValidateDuplicateActivityAsync` also skips flagged rows. An adopted `OverallActive` or `OverallInLevel` activity doesn't count, so the employee can submit the same activity again.
- `RevertApprovalAsync` refuses any flagged row (`CarriedOverNotRevertible`). That protects clones, but it also blocks reverting an adopted activity after it's approved.
- Don't add new checks on the flag to exclude clones. They catch adopted activities as well. Check the status where you can. Where status can't tell them apart (approved rows), ask the PO before relying on the flag.

Found on 2026-10-16: a run that followed the "exclude carry-over clones" comments refused to change an adopted activity. The run that understood the flag's second meaning got it right.
