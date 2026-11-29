# Saving a stale investigation reason reopens a concluded investigation

- **Component:** frontend investigation forms, together with the backend investigation update endpoint
- **Files:**
  - `frontend/src/features/investigations/components/forms/InvestigationReason.tsx` (lines 56-64)
  - `frontend/src/features/investigations/components/forms/InvestigationFindings.tsx` (lines 110-116)
  - `backend/src/api/investigation.rs`, `apply_update` (lines 357-430) and `polling_station_investigation_update` (lines 544-614)
- **Checked at commit:** `2a021af9` (Add HSB radio button when creating user (#4415))
- **Type:** lost update caused by stale client state, plus a success message that is shown before the request is sent
- **Impact:**
  - the investigation's findings and its concluded state are lost;
  - a completed committee session goes back to data entry, and its generated documents are deleted;
  - the user is told the save succeeded even when it failed.
- **Likelihood:** low to medium. It needs two browser tabs or two coordinators working on the same investigation.

## Summary

The "reason" form sends back the whole investigation update, not only the reason.
It fills in `findings` and `corrected_results` from the investigation as it was
when the page was loaded. If the investigation was concluded in the meantime
(in another tab, or by another coordinator), the form still holds the old
"in progress" data, so `corrected_results` is missing from the request.

The backend reads a missing `corrected_results` on a concluded investigation as
an explicit request to reopen it. So a coordinator who only meant to fix a typo
in the reason reopens the investigation without knowing it.

## How it works

### Frontend: the form sends data from page-load time

`InvestigationReason.tsx` gets `investigation` from `useElection(pollingStationId)`.
That is the election context loaded when the page opened; it is only refreshed
when something calls `refetch()` explicitly. On submit it does this (lines 56-64):

```ts
pushMessage(getInvestigationUpdatedMessage(pollingStation, currentCommitteeSession.status));
void refetch();
return update({
  reason,
  findings: investigation.findings,                   // value from page load
  corrected_results: investigation.corrected_results, // value from page load
});
```

- While the investigation is in progress, `findings` and `corrected_results` are
  `undefined`, so they are left out of the JSON body.
- The success message is pushed and `refetch()` is started **before** the update
  request is sent. The form uses `useCrud` with `throwAllErrors: true`, so a
  failed request goes to the error page, but the "updated" message is already
  queued and appears on a later page.

### Backend: a missing field means "reopen"

`apply_update` (`backend/src/api/investigation.rs`, from line 357) picks the
transition from the **current** status in the database and the **requested**
`corrected_results`:

| Current status (database) | `corrected_results` in request | Result |
|---|---|---|
| InProgress | missing | update the reason (intended use of the form) |
| InProgress | present | rejected (concluding has its own endpoint) |
| **Concluded (with or without new results)** | **missing** | **reopen to InProgress** (line 376) |
| ConcludedWithoutNewResults | `false` | update reason and findings |
| Concluded… | `true` / `false` | switch between "with" and "without" new results |

Reopening (`reopen_investigation`, lines 461-480, and `InvestigationStatus::reopen`
in `backend/src/domain/investigation.rs`) keeps only the reason. **The findings
are discarded.** Any linked data entry is deleted too, but only if it is still
empty; see "What is protected" below.

After any successful update, `polling_station_investigation_update`
(lines 600-608) moves a `Completed` committee session back to `DataEntry`. That
status change deletes the session's generated documents.

## The bad case, step by step

1. **Coordinator A** opens "edit reason" for the investigation of polling station
   12. The investigation is `InProgress`, so the form holds
   `findings = undefined` and `corrected_results = undefined`.
2. **Coordinator B**, or A in another tab, concludes the investigation: findings
   "Recount showed no differences", without new results. Then B completes the
   committee session and downloads the documents.
3. **Coordinator A** fixes a typo in the reason and clicks save. The request body
   is `{ "reason": "…" }`, with no `corrected_results`.
4. **The backend** sees a concluded investigation and no `corrected_results`, so
   it reopens:
   - the investigation is back to `InProgress`;
   - the findings "Recount showed no differences" are gone;
   - the committee session goes from `Completed` back to `DataEntry`;
   - the generated documents are deleted.
5. **Coordinator A** sees the normal "investigation updated" message and has no
   reason to think anything else happened.

The audit log does record the update and the status change, so the old findings
can be recovered from it. Nothing in the UI points to it, though.

## Other variants of the same staleness

- **Loaded as "concluded without new results", switched to "with new results" elsewhere.**
  The stale form sends `corrected_results: false`, so the backend switches back
  to "without new results". If the new data entry is still empty, it is deleted
  silently.
- **`InvestigationFindings.tsx` (lines 110-116)** sends `reason: investigation.reason`
  from page-load time. A reason edited in the meantime in another tab is
  overwritten with the old text. This is a plain lost update, smaller in impact.

## What is protected

- **A linked data entry that contains data is not deleted.**
  `delete_linked_data_entry` (lines 431-456) returns a 409
  `InvestigationHasDataEntryOrResult` when the data entry is not `Empty` and the
  request doesn't contain `accept_data_entry_deletion: true`. The reason form
  never sends that flag. So when results were already entered for the
  investigation, the stale save fails instead of deleting them. The user then
  lands on the error page, still with the "updated" message queued.
- **Loaded as concluded, reopened elsewhere:** the stale form sends a
  `corrected_results` value for an `InProgress` investigation, which the backend
  rejects. No damage.

## Tests

- `InvestigationReasonPage.test.tsx` only covers a fresh, successful update.
- There is no test where the investigation changes between page load and save,
  and none for an update that fails.
- The backend reopen behaviour itself is tested in
  `backend/tests/integration_tests/investigation_integration_test.rs`; it is
  intended behaviour when asked for explicitly.

## Suggested fix

1. **Let the reason form send only what it changes.** The reason form should
   never be able to trigger a status transition. Options:
   - a reason-only endpoint or request shape that the backend treats as "change
     the text, keep the status";
   - or make reopening explicit, e.g. a `reopen: true` field or its own
     endpoint, instead of inferring it from a missing `corrected_results`.
2. **Optionally, reject stale writes.** Send the status the form was based on and
   let the backend return a 409 if it changed.
3. **Show the success message and refetch only after the request succeeded.**
   `InvestigationReason.tsx` lines 58-59 and 83 should move into the
   `isSuccess(response)` branch, the way `InvestigationFindings.tsx` already does it.

## Suggested tests

1. **Frontend** (`InvestigationReasonPage.test.tsx`):
   - render the page with an `InProgress` investigation;
   - make the MSW handler respond as if the investigation is concluded, or assert
     the request body;
   - check that saving the reason does not send a body the backend would read
     as "reopen".
2. **Frontend:** a failed update (409/500) must not push the "updated" message.
3. **Backend** (`investigation_integration_test.rs`): once the fix is in, a
   reason-only update on a concluded investigation keeps it concluded and keeps
   its findings.
