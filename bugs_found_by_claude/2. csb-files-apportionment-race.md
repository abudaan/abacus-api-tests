# CSB documents can be generated from an apportionment that is no longer finalised

- **Component:** backend, report file generation for CSB elections
- **File:** `backend/src/domain/report/files.rs`, `get_files_csb_election` (lines 224-258)
- **Checked at commit:** `2a021af9` (Add HSB radio button when creating user (#4415))
- **Type:** race condition (time-of-check to time-of-use)
- **Impact:** wrong signed results documents (PV, EML, attachment) are stored and served from then on; concurrent downloads return a 500
- **Likelihood:** low, but the error goes unnoticed once it happens

## Summary

`get_files_csb_election` checks that the apportionment is finalised on a plain
connection, releases that connection, and only then opens a write transaction to
generate and store the files. Inside that transaction the apportionment state is
read again, but it is not checked to still be `Finalised`. An apportionment reset
that lands between the two steps makes the files be generated from the reset
(`Uninitialised`) state, and those files are then stored permanently.

The GSB counterpart, `get_files_gsb_election` (lines 184-222 of the same file),
does the check and the generation in one `begin_immediate` transaction, so it
does not have this gap.

## How it works

`get_files_csb_election` runs in two separate steps:

1. **Check (lines 229-246), on a plain connection without a transaction:**
   - the committee session is `Completed`;
   - it has a start date/time;
   - the results are complete;
   - the apportionment state is `Finalised`;
   - some files are missing (`needs_generation()`).
2. **`drop(conn)` (line 247).** From here on nothing holds the state in place.
3. **Generate (lines 250-254), in a new `begin_immediate` transaction.**
   `generate_and_save_files_csb_election` (lines 102-146):
   - reads the apportionment state again (line 110);
   - reruns the apportionment with that state's deceased candidates and drawn lots (lines 118-126);
   - saves the generated files.

The second read at line 110 goes through `service::apportionment::get_state`
(`backend/src/service/apportionment.rs`, lines 49-70). It only checks that the
session is `Completed`; it does not check `is_finalised()`. Whatever happened
between steps 1 and 3 is what the documents are built from.

## What can happen in the gap

| Concurrent action | Result |
|---|---|
| **Resume data entry** (Completed → DataEntry) | **Caught.** `get_state` inside the transaction sees the session isn't `Completed`, so the request fails and the transaction rolls back. |
| **Apportionment reset, and the election needs drawing lots** | **Caught.** The reset state has no drawn lots, so `apportionment::process` doesn't complete and returns `ApportionmentNotCompleted`. The transaction rolls back. |
| **Apportionment reset, no drawing lots needed** | **Wrong files are stored.** See the step-by-step scenario below. |
| **Two downloads at the same time** | **500 error.** Both requests see missing files in step 1. The first generates and commits. The second waits for the write lock, generates again and violates `UNIQUE (committee_session_id, file_type)` (`backend/migrations/8_files.sql`, line 12). Nothing is corrupted, but the user sees an error. |

## The bad case, step by step

1. **Coordinator A** requests the documents download. Step 1 passes: the
   apportionment is `Finalised`, with deceased candidate 4.4 registered.
2. **Coordinator B**, or A in another browser tab, resets the apportionment.
   `reset_apportionment_state`
   (`backend/src/api/apportionment/handlers/reset_apportionment_state.rs`, lines 31-53):
   - sets the state to `Uninitialised`;
   - deletes the session's files;
   - leaves the session `Completed`;
   - commits.
3. **A's request** gets the write lock and continues with step 3:
   - `get_state` returns `Uninitialised`, so there are no deceased candidates and no drawn lots;
   - the apportionment completes, and may now give a seat to candidate 4.4, who has died;
   - the PV, EML and attachment are saved.
4. **The coordinator redoes the apportionment and finalises it again.**
   Finalising does not delete files; only `reset_apportionment_state` and the
   Completed → DataEntry status change call `delete_committee_session_files`.
   `CsbFiles::needs_generation()` (`backend/src/domain/report/structs.rs`) only
   checks whether files exist. So from then on every download serves the files
   from step 3, which match neither the old nor the new apportionment.

The impact depends on what was registered:

- **No deceased candidates:** the regenerated result is identical, so nothing goes wrong.
- **Deceased candidates registered:** the stored seat assignment ignores them.

This is especially nasty because people usually reset the apportionment
precisely because something about the deceased candidates was wrong.

## How likely is it

The gap is small: a few queries plus the wait for the write lock. It needs two
actions at almost the same moment, either by two coordinators or by one
coordinator with two tabs open. That is unlikely, but nothing would ever reveal
it afterwards: the files look valid and are served from then on.

## Suggested fix

Make `get_files_csb_election` match `get_files_gsb_election`: open
`begin_immediate` at the start and do everything in that one transaction:

- the status, date and completeness checks;
- the `is_finalised()` check;
- the existing-files lookup;
- the generation and saving.

This closes both the reset race and the 500 on concurrent downloads.

As extra protection, `generate_and_save_files_csb_election` could refuse a state
that isn't `Finalised` itself.

## Suggested tests

A race like this is hard to test deterministically, but these two tests cover it:

1. **Two downloads at the same time** (integration test in
   `backend/tests/integration_tests/report_integration_test.rs`, using
   `tokio::join!`): both requests should return 200 with identical files. This
   fails today with a 500 on one of the requests and passes after the fix.
2. **A unit test** that calls the CSB generation inside a transaction where the
   apportionment state isn't `Finalised`, expecting an error. This pins down the
   extra protection.
