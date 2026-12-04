# M18 Peer Reproduction: the instrument

**Survey name (Qualtrics and Brightspace): `M18 Peer Reproduction`.**

**Status.** Hand-authored on 2026-12-04 (D95) from the M18 brief and modeled on the
M13 Poster Peer Review form (`poster_peer_review_survey.md`). It replaces the
`lastname_m18.pdf` reproduction report: the form responses are the M18 submission,
one per package other than the student's own. On Brightspace the student also uploads
a screenshot of each response's summary page, as a record only.

`qualtrics_m18_peer_reproduction.txt` in this folder is the Qualtrics Advanced Format
import file and the source of truth for the question wording. It carries a
placeholder where the roster goes, so this public file never names a student. The
copy that was actually imported, with the names filled in, is private:
`_adm/student_research/2026Fall/peer_reproduction/qualtrics_m18_peer_reproduction_2026F.txt`.

**Built in Qualtrics on 2026-12-04** as *HONR 46400: M18 Peer Reproduction* (survey
`SV_1Oi2KdIpxA6X2bY`), imported from the private copy above, then set by hand in the
editor:

- **Force Response** on every answerable question except the optional `more`.
- **Self-review guard.** `package` carries forward the **unselected** choices of
  `evaluator`, with its own static choices removed and a page break between the two,
  so a student never sees their own package. Verified in preview on 2026-12-04:
  choosing one name leaves the other three.
- **End of survey:** *Include response summary*, so students can save their answers
  and screenshot the summary for Brightspace.
- **Back button on**, finish later on.
- **Availability:** Mon Dec 7, 12:00 AM to Tue Dec 15, 12:00 AM (Eastern). That is the
  Fri Dec 11, 11:59 PM deadline plus the three late days the M18 penalty allows; the
  response timestamps are what the late rule reads.

**The links live only in the Brightspace M18 assignment description** (the form and
the view-only shared folder of packages), never in the brief, the PDF, or any tracked
file. If the wording changes, re-import into the same project and publish again; the
link stays the same.

## The questions

| ID | Type | Question |
|---|---|---|
| `intro` | text | One response per other package, three in all; setup before anything runs; every value from your own rerun; responses are graded, ratings and feedback go to the author and are not the author's grade |
| `evaluator` | single choice | Your name (roster) |
| `package` | single choice | Whose package you are evaluating (carried forward: everyone but you) |
| `setup` | essay | The setup record: version or manifest date, contents against the manifest, the clean environment, the date, the run time (Component 1) |
| `run_extent` | single choice | How far the cold run got from the written instructions alone (five levels, including the data-access boundary) |
| `asked_author` | single choice | Whether you asked the author anything, and whether the instructor authorized it |
| `table` | essay | The reproduction table: tolerance first, then one line per poster and claim-to-evidence number, with both uncertainties and matched / not matched / could not run (Component 2) |
| `verdict` | single choice | Reproduced · reproduced after documented workarounds · partly reproduced · not reproduced (Component 3) |
| `verdict_defense` | essay | The verdict defended from the table and labelled an independent cold run |
| `boundary` | essay | The claim-boundary note on the README's one-line finding |
| `stalls` | essay | Stalls and workarounds ranked by threat: where, what, code defect or missing instruction, the workaround, the preventing change (Component 4) |
| `ratings` | matrix, 9 × 1–5 | README · environment record · data or access recipe · runs without edits · pinned seed · numbers trace to the package · uncertainty comes back · licence and permissions · finding within the reproduced numbers (Component 5) |
| `overall` | single choice, 1–5 | Overall readiness for a stranger to rerun |
| `works` | essay | One located thing that works |
| `fix_first` | essay | The first fix, located, with the stall it prevents |
| `more` | essay, optional | Anything else for the author |
| `ai_used` | single choice | Whether AI was used |
| `ai_ledger` | essay | AI Research Ledger rows with their eight fields, or one row saying no AI and how the table was verified (Component 6) |
| `permissions` | confirmation | Used only for this evaluation, shared with no one, local copies deleted after the last response |

## Grading

Each response is scored out of 100 with the rubric in
`_research_project/2026Fall/milestone_18_peer_reproduction.md` (the cold run 20, the
reproduction table 25, stalls and threat ranking 20, verdict and claim boundary 15,
feedback for the author 10, the ledger 10), with that brief's hard caps applied per
response. **The M18 score is the mean of the student's per-response scores**; a
missing expected response scores 0, and a package absent from the folder by
Wednesday leaves the mean over the packages that were there. The ratings and feedback
are sent to each package's author as feedback and enter no one's grade.
