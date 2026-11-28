# Candidate numbers in results are not checked against the election

- **Component:** backend results validation
- **Files:**
  - `backend/src/domain/results/political_group_candidate_votes.rs`, `Validate for PoliticalGroupCandidateVotes` (lines 99-134) and `Compare for CandidateVotes` (lines 146-151)
  - `backend/src/domain/tabulation.rs`, `PoliticalGroupCandidateVotes::add` (lines 271-303)
- **Checked at commit:** `2a021af9` (Add HSB radio button when creating user (#4415))
- **Type:** missing validation; invalid data is stored as final and only fails much later
- **Impact:** a data entry with candidate numbers that don't exist in the election can become `Definitive`. Generating documents or running the apportionment then fails with a 500, after data entry is finished, and the error doesn't say which polling station or sub committee caused it.
- **Likelihood:** low. The frontend always sends the right numbers, so it takes a direct API call, a buggy client or an unusual import file.

## Summary

Every data entry contains, per political group, a list of candidates with their
vote counts. Each element carries a candidate `number`. Validation only checks:

- that the list has as many elements as the party has candidates;
- that the numbers increase.

It never checks that the numbers are the candidates' actual numbers. So for a
party with 3 candidates, `[1, 2, 7]` passes.

The mismatch is only noticed during tabulation, when the votes of all data
entries are added up per candidate. That happens when documents are generated or
the apportionment runs, long after the entry was accepted as final.

## How it works

### Validation accepts any increasing numbers

`Validate for PoliticalGroupCandidateVotes` (lines 99-134):

```rust
if pg.candidates.len() != self.candidate_votes.len() {
    return Err(DataError::new("incorrect number of candidates"));
}
let mut prev_number = CandidateNumber::from(0);
for (i, cv) in self.candidate_votes.iter().enumerate() {
    if cv.number <= prev_number {
        return Err(DataError::new("candidate numbers are not increasing"));
    }
    prev_number = cv.number;
    validation_results.join(cv.validate(election, ...)?);  // only checks the vote count
}
```

`CandidateVotes::validate` (lines 153-161) only validates `votes`. Nothing
compares `cv.number` with `pg.candidates[i].number`.

### Tabulation is the first place that notices

`ElectionTotals::tabulate` builds totals from the election's real candidate list,
then adds every data entry's results to it. `PoliticalGroupCandidateVotes::add`
(`tabulation.rs`, lines 271-303) looks each candidate up by number. When the
number doesn't exist it returns:

```
APIError::AddError("Attempted to add candidate '7' votes in group '1', but no such candidate exists",
                   ErrorReference::InvalidVoteCandidate)
```

This is a 500 error. `tabulate` is called when:

- generating the results documents (`backend/src/domain/report/structs.rs`, lines 191 and 202);
- running the apportionment for CSB elections (`backend/src/service/apportionment.rs`).

The checks that decide whether all results are complete
(`are_results_complete_for_committee_session` in `data_entry_repo.rs`) don't
tabulate. So the committee session can be completed normally, and the error only
shows up when someone downloads the documents or starts the apportionment.

## How bad numbers can get in

### 1. Two entries sent through the API (GSB and CSB)

The frontend builds the candidate list from the election, so the UI always sends
`1..n`. A client that calls the API directly and sends `[1, 2, 7]` in both the
first and the second entry:

1. Both entries pass validation.
2. `finalise_second_entry` (`backend/src/domain/data_entry.rs`, line 734) compares
   the entries with `==`. They are identical, so the second entry becomes
   `Definitive`.
3. Data entry is complete, and the coordinator completes the committee session.
4. Downloading the documents fails with `InvalidVoteCandidate`.

### 2. CSB data entry import from a GSB's EML file

For CSB elections, the first entry of a sub committee can be imported from the
EML file the GSB produced (`backend/src/api/election/handlers/data_entry_import.rs`,
line 351). The candidate numbers come straight from the EML candidate identifiers
(`backend/src/eml/count.rs`, lines 138-158), and the same validation applies. The
file is signed by the GSB, so in practice its numbers match. But if they ever
deviate (another candidate list at the GSB, a bug in an EML producer), an odd
interaction follows. This is derived from reading the code; no test covers it:

1. The imported first entry has numbers `[1, 2, 7]`; the second entry, typed in
   the UI, has `[1, 2, 3]` with the same votes.
2. `finalise_second_entry` uses `==` on the full results, numbers included. The
   entries are not equal, so the status becomes "entries different".
3. The difference report uses `Compare`, and `Compare for CandidateVotes`
   (lines 146-151) compares only `votes`, matched by position. So **no field is
   reported as different**.
4. The coordinator is asked to resolve differences that the screen doesn't show.
   Choosing to keep the first (imported) entry makes the bad numbers `Definitive`.

## Why it matters

- **No wrong totals reach the documents.** Tabulation refuses the data instead of
  counting votes for the wrong candidate. So this is not silent corruption of the
  final result.
- **But invalid data is accepted as final.** The problem surfaces at the worst
  moment: after data entry is complete, during document generation or the
  apportionment.
- **The error is hard to act on.** The error message names the party and
  candidate number, but not the polling station or sub committee. The coordinator
  has to find the bad entry and delete it before work can continue.
- **The test gap hides it:**
  - no test sends non-existent candidate numbers;
  - neither "not increasing" error message appears in any test;
  - the `InvalidVoteCandidate` branch of `add` is never triggered by a test
    (the negative tabulation tests only assert `is_err()`).

## Suggested fix

In `Validate for PoliticalGroupCandidateVotes`, compare each element with the
election's candidate at the same position:

```rust
for (i, (cv, candidate)) in self.candidate_votes.iter().zip(&pg.candidates).enumerate() {
    if cv.number != candidate.number {
        return Err(DataError::new("candidate number does not match the election"));
    }
    ...
}
```

This replaces the "increasing" check: if the numbers match the election's list
exactly, they are increasing and unique by definition.

Optionally, also make `Compare for CandidateVotes` report a different candidate
number, so a mismatch is never shown as "different, but nothing highlighted".

## Suggested tests

1. **Unit test** in `political_group_candidate_votes.rs`: a political group with
   candidates 1-3 and results `[1, 2, 7]` must fail validation. The same goes for
   `[1, 3, 2]` (not increasing).
2. **Integration test** in `data_entries_integration_test.rs`: saving a first
   entry with a non-existent candidate number is rejected with a validation
   error, so it can never be finalised.
3. **Unit test** in `tabulation.rs`: tabulate with a result containing a
   non-existent candidate and assert
   `AddError(_, ErrorReference::InvalidVoteCandidate)` specifically, not just
   `is_err()`.
4. **CSB import test** in `data_entry_import.rs`: an EML file with a candidate
   identifier that isn't in the election must be rejected at import.
