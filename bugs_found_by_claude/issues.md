I found a dozen real gaps where data could be corrupted. Four of them are actual bugs I confirmed by reading the code, not just missing tests. The core data-entry state machine and the frontend reducer and cache are well tested. The weak spots are around them: concurrency, multi-step transactions, cached documents, and requests built from stale or unchecked data.

I had three reviewers go through the code in parallel (backend data entry, backend lifecycle and imports, frontend) and then checked their main claims myself. Nothing was changed and no tests were run.

## Confirmed bugs, all untested

1. **Editing a session's date or location after completion doesn't refresh the documents.** The update handler at [committee_session.rs:278-321](backend/src/api/committee_session.rs#L278-L321) runs in any status and never deletes the generated files. `needs_generation` at [structs.rs:96](backend/src/domain/report/structs.rs#L96) only checks whether files exist. So the cached PDF/EML with the old date keeps being served. Polling station changes do send the session back to data entry and clear the files; this edit doesn't. I didn't check whether the frontend hides this edit once a session is completed.

2. **CSB documents can be generated from an apportionment that isn't finalised.** [files.rs:224-258](backend/src/domain/report/files.rs#L224-L258) checks `is_finalised()` on one connection, releases it, and generates the files in a separate transaction that doesn't check again. If an apportionment reset lands in between, wrong files get stored and are served from then on. The GSB function directly above does everything in one transaction. Two downloads at the same moment also cause a 500 on the unique constraint.

3. **Saving a stale investigation reason reopens a concluded investigation.** [InvestigationReason.tsx:56-64](frontend/src/features/investigations/components/forms/InvestigationReason.tsx#L56-L64) sends `corrected_results` as they were when the page loaded. If the investigation was concluded in the meantime (another tab or another coordinator), the field is missing. The backend ([investigation.rs:377](backend/src/api/investigation.rs#L377)) treats a missing field as "reopen", which discards the findings and the linked data entry. The same page also shows "updated" and refetches before the request is even sent.

4. **Candidate numbers aren't checked against the election.** [political_group_candidate_votes.rs:149-161](backend/src/domain/results/political_group_candidate_votes.rs#L149-L161) only checks the count and that numbers increase, so `[1,2,7]` is accepted. Two identical entries become Definitive, and the error only appears at tabulation, after data entry is finished. The frontend UI always sends correct numbers, so this mainly matters for direct API calls and imports.

## Bugs the reviewers suspected, not yet confirmed by me

- **Double-clicking Save in the election wizard may create two elections.** [CheckAndSave.tsx:70-102](frontend/src/features/election_create/components/CheckAndSave.tsx#L70-L102) has no in-flight guard. The reviewer found no duplicate check in the backend import handler.
- **A CSB import with zero sub committees may reach Completed with no results.** The handler at [election.rs:775-795](backend/src/api/election.rs#L775-L795) skips the `ready_for_data_entry` check, and the completeness check is then trivially true.
- **Deceased candidates are not validated against the election.** Any party/candidate number is accepted and ends up in model P22-2 ([apportionment_state.rs:249-268](backend/src/domain/apportionment_state.rs#L249-L268)).

## Missing tests in areas that matter most

- **No concurrency tests anywhere in the backend.** There is no optimistic locking either; `data_entry_repo::update` overwrites without a version check, and safety relies entirely on `BEGIN IMMEDIATE` plus checking the state again inside each transaction. Untested scenarios:
  - two typists claiming the same entry;
  - two coordinators resolving differences at once;
  - a stale browser tab saving after a coordinator reset the entry.
- **Rollback after a failure midway is never tested.** This covers reset, `delete_data_entry`, polling station delete, and a failed election import (for example duplicate polling station numbers in the EML). No test checks that nothing was left behind.
- **Copying polling stations into a new committee session is untested.** In [polling_station_repo.rs:485-522](backend/src/repository/polling_station_repo.rs#L485-L522), the `prev_data_entry_id` chain over three or more sessions is never asserted, and `polling_station_repo` and `committee_session_repo` have no tests of their own.
- **The two places that decide which data entry counts don't agree, and neither is tested.** In [data_entry_repo.rs:252-256](backend/src/repository/data_entry_repo.rs#L252-L256), tabulation takes a linked Definitive entry without checking the investigation. The completeness check does look at the investigation state. It's only safe as long as reopening an investigation always removes the link.
- **The 409 for next-session data entry without a concluded investigation** ([data_entry.rs:197-210](backend/src/api/data_entry.rs#L197-L210)) is only tested in the frontend.
- **Several handlers don't check that the session is the current one.** Save, finalise, discard and resolve call `validate_and_get_data` without it. This matters because a session-N entry is the baseline for session N+1; only claim is tested.

## Frontend

- **Double submit is barely guarded.** No test anywhere uses a double-click. Shift+Enter in data entry ([useFormKeyboardNavigation.ts:98](frontend/src/features/data_entry/hooks/useFormKeyboardNavigation.ts#L98)) skips the disabled button. The resolve-differences and drawing-lots buttons aren't disabled while a request is in flight.
- **Resolving differences sends only the chosen action**, with no reference to the entries the coordinator actually compared. The error and 409 paths are untested.
- **Pasting a formatted number gets truncated silently (low risk).** `maxLength: 9` cuts the pasted text before the dots are stripped, so pasting `" 1.234.567"` stores `123456`. This only affects values of 1 million or more, so it's not realistic for a single polling station, but it is untested.

## Smaller gaps

- **No `UNIQUE(election_id, number)` on `committee_sessions`.** Every "current session" lookup relies on `ORDER BY number DESC`.
- **No database constraint stops one data entry row being shared** by a polling station and a sub committee.
- **`progress` accepts 0–255**, and finalising doesn't require 100%.




Nothing from the first audit has been fixed: all 31 findings are still present in the new version. The 15 new commits didn't touch any of that code except for moving it around. The new code added a few more gaps, but no confirmed bugs.

## New gaps from the recent changes

- **Sub committees are now identified by name, but names aren't unique.** No constraint or import check stops two sub committees with the same name, and authority ids aren't unique either. The delete and resolve-differences confirmations now show only the name, so a coordinator could act on the wrong one. For importing data entries, a name mismatch is rejected rather than matched to the wrong committee, but that path isn't tested.
- **The data entry picker matches on one number but shows another (latent).** [DataEntryPicker.tsx:61](frontend/src/features/data_entry_home/components/DataEntryPicker.tsx#L61) matches on `number`, which comes from the region key, but the list shows `authority_id`, which comes from the managing authority ([election.rs:823-835](backend/src/api/election.rs#L823-L835)). In practice the two are usually the same code, but nothing enforces it. Every mock has them equal, and the e2e test clicks the list instead of typing a number, so a mismatch would never show up in tests.
- **The delete confirmation for a data entry uses the status from when the page loaded.** The DELETE call carries no expected status. If the second entry was finalised in the meantime, the dialog says one entry will be deleted but both are. Only a 401 error is tested, and there is no e2e test for deletion at all.
- **The data entry import tests never check that the hash is in the request.** The backend still requires and checks the hash on the final save, so nothing can be finalised without it. But a regression could show a step as verified when it isn't, and the tests would still pass.
- **The test deduplication (#4401) lost a few assertions.** `counting_method` and `number_of_voters` are no longer checked on a GSB import with polling stations. The hard-coded hash values were replaced by the same function the code under test uses, so the tests no longer pin the hash algorithm.
- **The session-expiry audit logging (#4364) is only tested at helper level.** No integration test checks that a login actually writes the new audit events. When an admin resets a password, the removal is logged under the target user, without the admin who caused it.
