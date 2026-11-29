# Editing a completed session's date or location keeps serving the old documents

- **Component:** backend committee session update and report file generation (with a frontend design question)
- **Files:**
  - `backend/src/api/committee_session.rs`, `committee_session_update` (lines 273-316)
  - `backend/src/domain/report/structs.rs`, `needs_generation` (lines 96-109 for GSB, 141-147 for CSB)
  - `backend/src/service/committee_session.rs`, `change_committee_session_status` (lines 97-150)
- **Checked at commit:** `2a021af9` (Add HSB radio button when creating user (#4415))
- **Type:** missing status guard; cached documents are not invalidated
- **Impact:** the stored PV and EML show a session location and date/time that no longer match the database. Every later download serves those old documents.
- **Likelihood:** low. The UI does not offer this edit for a completed session; it takes a direct API call or typing the `/details` URL.
- **Reproduced:** yes, with an integration test (see below)

## Summary

The endpoint that updates a committee session's location and start date/time
accepts the change in any status, including `Completed`. It does not delete the
generated documents. Those documents print the location and date/time, and the
download code only regenerates documents that are **missing**, never ones that
are **outdated**. So after the update, the database says one thing and the
signed documents say another, and the old documents keep being served.

## Background: the details are printed in the documents

The committee session's location and start date/time appear in the PV models,
for example:

```
#input.committee_session.location #format_date_time(input.committee_session.start_date_time)
```

This line is in `backend/templates/` in:

- `model-na-31-1.typ` (line 40)
- `model-na-31-2.typ` (line 41)
- `model-na-14-1-versie-1.typ` (line 40)
- `model-na-14-1-versie-2.typ` (line 40)
- `model-na-14-2.typ` (line 39)
- `model-p-2a.typ` (line 33)
- `model-p-22-2.typ` (line 36)

So it is not "only metadata": the details are part of the content of the signed PV.

## How it works

### 1. The update has no status check and deletes nothing

`committee_session_update` (`backend/src/api/committee_session.rs`, lines 273-316):

1. checks the role;
2. checks that the location is not empty and the date/time parses;
3. checks that this is the current committee session;
4. runs `UPDATE committee_sessions SET location = ?, start_date_time = ?`
   (`committee_session_repo::update`, lines 245-273);
5. writes an audit entry and commits.

It does not check the status, and it does not call `delete_committee_session_files`.

### 2. Downloads only regenerate missing files

Every zip download goes through `get_files_gsb_election` or
`get_files_csb_election` (`backend/src/domain/report/files.rs`). Those only
generate when `needs_generation()` is true, and `needs_generation()` only checks
whether each file exists. It does not compare the stored files with the current
session details.

### 3. Files are only deleted on two specific actions

`delete_committee_session_files` is only called:

- on the status change Completed → DataEntry ("resume data entry",
  `backend/src/service/committee_session.rs`, lines 131-135);
- on an apportionment reset
  (`backend/src/api/apportionment/handlers/reset_apportionment_state.rs`, line 48).

An update of the details is neither, so the old files stay.

## Reproduction

This integration test (added to `backend/tests/integration_tests/report_integration_test.rs`
during the investigation; not committed) shows the behaviour:

```rust
/// The session location and start date/time are printed in the PV (Model_Na31-2.pdf).
/// After updating these details on a completed committee session, the next download
/// should contain a regenerated PV and not the previously stored one.
#[test(sqlx::test(fixtures(
    path = "../../fixtures",
    scripts("election_2", "signing_keypair", "users")
)))]
async fn test_gsb_zip_download_regenerated_after_details_update_on_completed_session(
    pool: SqlitePool,
) {
    let addr = serve_api(pool).await;
    let cookie = login(&addr, CoordinatorGSB).await;
    let election_id = 2;
    create_cso_result(&addr, 201, election_id).await;
    create_cso_result(&addr, 202, election_id).await;
    complete_committee_session(&addr, &cookie, election_id, 2).await;

    let url = format!(
        "http://{addr}/api/elections/{election_id}/committee_sessions/2/download_zip_results"
    );
    let prefix = "definitieve-documenten_gr2024_heemdamseburg_gemeente_heemdamseburg-";
    let pdf_crc = |files: &[(String, u32)]| {
        files
            .iter()
            .find(|(name, _)| name == "Model_Na31-2.pdf")
            .map(|(_, crc)| *crc)
            .expect("zip should contain Model_Na31-2.pdf")
    };

    let files_before = get_files(download_zip_assert(&cookie, &url, prefix).await).await;

    // Update location and date/time while the session stays completed
    update_committee_session_details(
        &addr, &cookie, election_id, 2, "Een andere locatie", "2024-11-01", "13:37",
    )
    .await;
    let session = get_election_committee_session(&addr, &cookie, election_id).await;
    assert_eq!(session["status"], "completed");
    assert_eq!(session["location"], "Een andere locatie");

    let files_after = get_files(download_zip_assert(&cookie, &url, prefix).await).await;

    assert_ne!(
        pdf_crc(&files_before),
        pdf_crc(&files_after),
        "Model_Na31-2.pdf was not regenerated after updating the committee session details"
    );
}
```

Result:

1. The first download generates the PDF (log: `Compile took 272 ms`).
2. `PUT /api/elections/2/committee_sessions/2` returns `204`. The session stays
   `completed`, with the new location in the database.
3. The second download takes 2 ms and compiles nothing.
4. `Model_Na31-2.pdf` has the same CRC32 (`517587940`) both times. It is the
   stored PV with the old location and date.

```
assertion `left != right` failed: Model_Na31-2.pdf was not regenerated after updating the committee session details
  left: 517587940
 right: 517587940
```

## Why users don't run into it

- **The UI hides the edit.** In `CommitteeSessionCard.tsx` the "details" button
  is only added for `created`, `in_preparation`, `data_entry` and `paused`. The
  `completed` case (line 204) doesn't add it.
- **The one route there is safe.** The only way from a completed session to the
  details page is `ElectionReportPage.tsx` (lines 31-33). It redirects to
  `/details#redirect-to-report` only when the details are still **missing**.
  Documents can't exist then, because file generation requires a start date
  (`files.rs`, lines 196 and 234).
- **The normal flow cleans up.** To change anything else after completion, a
  coordinator resumes data entry (Completed → DataEntry). That deletes the files,
  and completing again regenerates them with the current details.

So it needs a direct API call, or typing `/elections/{id}/details` in the
address bar of a completed session. The backend checks other "is this allowed in
this status?" rules itself, so this one stands out.

## A design question behind it

Completing a session does **not** require the details. The status transition to
`Completed` doesn't check location or date/time, and the frontend asks for them
later, when the documents are requested (the `#redirect-to-report` flow). That
is why updates in `completed` can't simply be rejected today: that flow depends
on them.

There is already a precedent for requiring the details. #4302 added
`verify_committee_session_details_exist` (`committee_session.rs`, line 108) to
`committee_session_create`, so a new session can't be created while the
completed one has no details. The backend therefore already treats "completed
without details" as incomplete; it just doesn't stop a session from getting into
that state.

## Suggested fix

Preferred: require the details when completing, and freeze them afterwards.

1. **Backend:** in the status change to `Completed`, call
   `verify_committee_session_details_exist`, the same way #4302 does for creating
   a session.
2. **Backend:** reject `committee_session_update` when the session is `Completed`
   (409, `InvalidCommitteeSessionStatus`). Changing the details then goes through
   resuming data entry, which is deliberate, audit-logged and deletes the files.
3. **Frontend:** ask for the details on `FinishDataEntryPage.tsx` before calling
   "complete" when they are missing.
4. **Frontend:** remove the `#redirect-to-report` redirect in
   `ElectionReportPage.tsx` and the `redirectToReportPage` branch in
   `CommitteeSessionDetailsPage.tsx`.

**Caveat, existing databases:** a database that already contains a completed
session without details would be stuck after steps 2 and 4: no documents, and no
way to add the details except by resuming data entry. If that's not acceptable,
keep allowing the update in `completed` while `start_date_time` is still empty,
purely as a fallback. No documents can exist in that case, so it is safe.

Alternative: keep allowing the update, but call `delete_committee_session_files`
in `committee_session_update` when the session is `Completed`. This is simpler,
but it silently replaces signed documents that may already have been printed,
signed and handed over, with nothing in the app showing that a second version
exists.

## Related: cleanup tied to one specific transition

The file cleanup runs only for exactly Completed → DataEntry. The state machine
also allows Completed → Created (`prepare_data_entry` in
`backend/src/domain/committee_session_status.rs`), and that transition doesn't
clean up.

Today this path is not reachable with files left behind. Both callers that move
a session to `Created` first move a completed session to `DataEntry`, which runs
the cleanup:

- polling station delete (`backend/src/api/polling_station.rs`, around line 451);
- investigation delete (`backend/src/api/investigation.rs`, `delete_investigation_for_polling_station`, lines 147-155).

It is still fragile. A future caller that goes straight from `Completed` to
`Created` would leave the documents behind. A more robust rule is to run the
cleanup whenever a session **leaves** `Completed`, whatever the target status.

## Suggested tests

1. **Integration test** (`committee_session_integration_test.rs`): completing a
   session without location or date/time fails.
2. **Integration test:** updating the details of a completed session returns 409.
   The test above can be turned into this, also checking that the downloaded PDF
   is unchanged.
3. **If the fallback is kept:** a session completed without details can still get
   them filled in, and the documents can then be downloaded.
4. **Unit test** for `change_committee_session_status`: every transition out of
   `Completed` deletes the session's files, not only the one to `DataEntry`.
