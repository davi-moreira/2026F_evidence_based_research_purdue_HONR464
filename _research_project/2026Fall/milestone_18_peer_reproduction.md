# Course milestone M18 — Peer Reproduction: Rerun a Colleague's Results

<!-- book-milestone-bridge:begin -->
> **Course milestone M18.** These instructions are complete on their own: you do not work from a book milestone page for this milestone.
<!-- book-milestone-bridge:end -->

## About the Research Project

Your semester project is **individual by default**: one researcher, one question,
carried from curiosity to a defended, reproducible claim. With instructor
approval, and only if at least three active projects remain and the required
peer-evaluation assignments are feasible, you may instead complete the same
chain as a group. The same five Final Project components apply
in either mode. Unless this brief marks a requirement as individual, an approved
group submits one shared artifact naming every member, and its shared rubric
rows receive a common score. Each member's AI Research Ledger and any other
requirement marked individual are scored per member, so recorded milestone
scores can differ only on those rows. Every member remains responsible for the
complete work and their own defense. Peer Evaluation remains a true peer
rating: group members rate every teammate; an individual-project researcher
is rated by two instructor-assigned project peers; nobody rates themselves. See
[Final Project — Grading and Project Modes](final_project_grading_and_project_modes.md).
It runs through milestones **M1–M18**, peaks publicly at the **Purdue Fall
Undergraduate Research Expo poster session (required)**, and closes here, with
your colleagues' results reproduced by you. Every milestone also appends at least
one row to your **AI Research Ledger** — the running record of what you handed to
AI and how you checked it. Milestone weights live in
[Final Project — Grading and Project Modes](final_project_grading_and_project_modes.md);
instructions and rubrics live one page per milestone, like this one.

In M17 you packaged your own work and ran it cold yourself, and you labelled that
run honestly: **"solo proxy; external cold run pending."** This milestone is the
external cold run. You become the stranger for your colleagues: you take **every
package in the course other than your own** and try to obtain each author's
results from their data, their code, and their written instructions alone. Each
of your colleagues does the same for yours. It is **the last milestone in the
chain**, and its 100-point score is one of the eighteen averaged inside Final
Project's **Milestone Deliverables** component.

---

## How the assignment works

- **The packages.** On **Monday, December 7**, every submitted M17 package goes
  into a shared folder, one subfolder per author. The link to the folder is in
  the M18 assignment on Brightspace. Evaluate **every package other than your
  own**: three packages, one form response each.
- **Class time is work time.** Monday's and Wednesday's classes are M18 work
  sessions. On Monday I present these instructions, and then the room works;
  Wednesday is all work time. Bring your laptop. A workable pace is one package
  in Monday's class, one in Wednesday's, and the third on your own by Friday.
- **You work from the written instructions alone.** Your colleagues sit in the
  same room, and you still do not ask an author how to run their package. Every
  place you would have asked is a finding, and it goes in your response. If a
  package will not run at all, record exactly where it stopped and tell me: I
  can authorize one question to the author, and you log it in the form.
- **AI help is optional.** You may use your AI assistant, or the GenAI Studio
  **Reproducibility Auditor**, to explain an error message, read unfamiliar code,
  or work out how to install a missing library. You may also do every run
  without AI. Either way, the judgments stay yours (see Component 6).
- **Respect each package's permissions.** Use your colleagues' data and code only
  for this evaluation. Do not copy, share, or post any of it, and delete your
  local copies once your last response is in. If a package ships an access recipe
  instead of the data, follow the recipe. If the data cannot reach you at all,
  reproduce every step the package lets you run, and record the boundary: that is
  a property of the package, not a failure of yours.
- **Your responses go to each author as feedback.** They are not part of the
  author's grade: I score each author's M17 myself. They are your M18 grade. Write as a careful colleague would,
  specific about what broke and generous about what worked.
- **Friday, December 11, has no class meeting.** It is the course's closing
  asynchronous session, and M18 is due that night.

---

## What to Submit

Due: **Friday, December 11, 11:59 PM.**

| # | Submission | Description |
|---|---|---|
| 1 | **The M18 Peer Reproduction form**, once for **every other package** | One response per package other than your own, three in all. Each response names the package and carries your setup record and cold run (Component 1), your reproduction table (Component 2), your verdict and claim-boundary note (Component 3), your stalls and workarounds ranked by threat (Component 4), your ratings and feedback for the author (Component 5), and your AI Research Ledger rows (Component 6). |
| 2 | **Three screenshots on Brightspace** | The summary page of each response, uploaded to the M18 assignment as your record. The form responses, not the screenshots, are what is graded. |

**The link to the form is in the M18 assignment description on Brightspace**,
beside the link to the shared folder of packages. The form responses are your
submission, and their timestamps are what the deadline reads. If you submit more
than one response for the same package, the last one counts. On Brightspace, under
the M18 assignment, upload a screenshot of the summary page each response shows
when you submit it, as your record that it went in.

**Keep the notebook you ran, with its outputs visible, until final grades are
posted.** I may ask to see it, to check a value in one of your tables.

---

## Purpose

A result a reader believes but cannot rerun is half a claim. In M17 you built the
other half for your own work, and you tested it yourself. But you carry every
undocumented step in your head, so your own run could not show what a stranger
would miss. This milestone supplies the strangers.

**Reproduction** means obtaining the same result from the same data and the same
code, following only the written instructions. It is not **replication**, which
gathers new data and asks whether the finding shows up again. You are not judging
whether a colleague's finding is true about the world. You are judging whether
their numbers come back from their package.

**Reproduce the uncertainty, not only the point estimate.** If the interval,
standard error, or sensitivity range does not come back, the result has not
reproduced, however well the headline number matched.

> **A question that often comes up here:** *"What if a colleague's package fails?
> Do I lose points?"* No. A package that does not reproduce is a finding, and
> finding it is exactly the job. You are scored on the quality of each
> reproduction: how cold the run was, how carefully you compared, how precisely you
> located what broke. An honest "this did not reproduce, and here is where it
> stopped" can earn full marks. A "reproduced" that you did not actually rerun
> cannot.

---

## Components

Each of your three responses carries all six components, for one package.

### 1. The setup record and the cold run

Before you run anything, record what you received and where you ran it: the
package's version or manifest date, what it contains (notebook, data or access
recipe, environment record, README, licence and permissions note,
claim-to-evidence table), and anything listed in the manifest that is missing.
Then record the environment: a **clean environment**, meaning a fresh session
with nothing left over from your own work or from the previous package, such as a
brand-new Colab runtime. Note the date and roughly how long the run took. The form
then asks how far the run got, and whether you asked the author anything.

### 2. The reproduction table

Run the package from the top, following its README and nothing else. Then write
one line for **every number on the author's poster** and in their
claim-to-evidence table:

*number as printed on the poster | where it appears | value your rerun printed |
uncertainty on the poster | uncertainty your rerun printed | matched / not
matched / could not run*

State your tolerance once, on the first line. With a fixed seed, a reproduced
number should match to the precision printed on the poster; say so if you accepted
anything looser, and why. Keep **could not run** separate from **not matched**:
the first is a gap in the package, the second is a number that came back
different. Every value comes from your own run, never from the poster.

### 3. The verdict and the claim-boundary note

Give one of four verdicts, and defend it from your table in a few sentences:

- **Reproduced**: every number and its uncertainty came back within your
  tolerance, from the written instructions alone.
- **Reproduced after documented workarounds**: the numbers came back, but only
  after steps the README did not give you (all listed in Component 4).
- **Partly reproduced**: some numbers came back and some did not, or some could not
  be run.
- **Not reproduced**: the headline number did not come back, or the package could
  not be run.

Label your run honestly: an **independent cold run** by you, of this package
version, on this date. Then add a short **claim-boundary note**: does the one-line
finding in the author's README say no more than the reproduced numbers and their
uncertainty support? If it says more, quote the sentence and say what it would
need to read instead.

### 4. Stalls and workarounds, ranked by threat

List every place the run stopped or confused you. For each one, record:

- **where** it happened (the README line, the cell, the file);
- **what** happened (the error, the missing file, the ambiguous step);
- **what kind** of failure it is: a **code defect** (the code itself is wrong or
  breaks) or a **missing instruction** (the code is fine, but a step the author
  knew was never written down);
- **how you got past it**, if you did, and the one documentation line or code
  change that would have prevented it.

Every **workaround** counts here, including any fix an AI tool suggested. The test
is whether the written instructions are enough, so any step you took that the
README did not give you is a finding, even when it worked. Then **rank the list by
threat to the result**, not by how easy each item is to fix: a silent change to a
headline number outranks ten broken paths.

### 5. Ratings and feedback for the author

Rate the package on nine points, from 1 (a stranger cannot use it) to 5 (a
stranger needs nothing more): the README's order of steps, the environment record,
the data or access recipe, a run with no code edits, pinned randomness, every
poster number traced to an output, the uncertainty coming back, the licence and
permissions note, and a one-line finding that claims no more than the reproduced
numbers. Then give an overall rating, name **one thing that works** (where it is
and why the author should keep it), and name **the first fix**: the one change
the author should make before anyone else reruns the package, where it goes, and
which stall it would have prevented. The ratings are feedback for the author and
are not part of the author's grade.

### 6. AI Research Ledger rows

AI help is optional, and the ledger rule is not. Every use of AI in a
reproduction gets a row in that response's ledger box (the eight fixed fields:
task delegated · tool used · prompt · output summary · decision · verification
method · remaining concern · responsible researcher), with the run or check that
tested the output against what actually happened. If you used no AI on a
package, write one row that says so and names how you verified your table.

An assistant may explain an error, read code with you, or compare two columns of
numbers. It may not decide whether a number matched, write your verdict, or
quietly repair a colleague's package so that it runs: a repair you did not
report turns a failed reproduction into a false pass. **Only you can mark a row
matched, and only you sign the verdict.**

**A missing ledger is not a minor lapse.** A response without its AI Research
Ledger row scores the *AI Research Ledger* row **0**, and that response is
**returned**: you submit it again, complete, before it is graded.

---

## Definition of Done

| Item | Specification |
|---|---|
| **Coverage** | One response for every package in the folder other than your own |
| **Setup record** | Package identified with its version or manifest date; contents checked against its manifest; clean environment, date, and time recorded, before anything ran |
| **Cold run** | Made from the written instructions alone; no question to the author unless I authorized it, and then logged |
| **Reproduction table** | A line for every poster number, each with its uncertainty; tolerance stated; matched / not matched / could not run marked honestly; values from your own run |
| **Verdict** | One of the four, defended from the table; labelled an independent cold run; claim-boundary note present |
| **Stalls and workarounds** | Every stall located and classed as a code defect or a missing instruction; every workaround listed, AI-suggested ones included; ranked by threat to the result |
| **Feedback** | Nine ratings and an overall rating; one located thing that works; one located first fix |
| **AI Research Ledger** | One row per AI-assisted step with its verification, or one row stating no AI was used, in every response |
| **Permissions** | Colleagues' data and code used only for this evaluation and not shared; local copies deleted after your last response |
| **Printed rerun** | Each notebook you ran, with outputs visible, kept until final grades are posted |
| **Where** | The M18 Peer Reproduction form, linked from the M18 assignment on Brightspace |

---

## Grading Rubric (100 points)

**Each response is scored out of 100 with this rubric, and your M18 score is the
mean of your response scores.** A package you were expected to evaluate and did
not counts as a response scored 0. If a colleague's package is not in the folder
by Wednesday's class, you evaluate the packages that are there, and your mean is
taken over those.

| Criterion | Exemplary | Proficient | Developing | Beginning |
|---|---|---|---|---|
| **The cold run** (20) | A genuinely cold run: clean environment, written instructions only, every step the package allows actually run, setup recorded in full before anything ran (18–20) | Cold and complete; one part of the setup record thin (14–17) | Partly cold (leftovers from your own session or the previous package, or steps skipped), or the setup record missing key parts (8–13) | No evidence the package was actually run (0–7) |
| **The reproduction table** (25) | Every poster number and its uncertainty compared with the value your run printed; tolerance stated; could-not-run kept separate from not-matched (23–25) | Complete; one line or one uncertainty compared loosely (18–22) | Headline numbers only, or uncertainty not compared (10–17) | No table, or values not from your own run (0–9) |
| **Stalls, workarounds and threat ranking** (20) | Every stall located and classed; every workaround listed, AI-suggested ones included; ranked by threat to the result; each with the line or change that would prevent it (18–20) | Complete; one item thin or the ranking loosely argued (14–17) | Stalls listed but not located, classed, or ranked (8–13) | No account of what broke or how you got past it (0–7) |
| **Verdict and claim boundary** (15) | One of the four verdicts, defended from the table; reproduction kept distinct from replication; honest independent-run label; a specific claim-boundary note (14–15) | Defensible; the claim-boundary note general (11–13) | Verdict stronger or weaker than the table supports (6–10) | No verdict, or a verdict the table contradicts (0–5) |
| **Feedback for the author** (10) | Ratings that follow from the run; what works and the first fix both located and concrete, the fix tied to a stall it would prevent (9–10) | Located and useful; one of the two items general (7–8) | Ratings or feedback that do not follow from the run, or that point to no place in the package (4–6) | No usable feedback (0–3) |
| **AI Research Ledger** (10) | Rows with verification for every AI-assisted step, or the no-AI row naming how the table was verified; on-format and complete (9–10) | Complete; one row thin on its verification (7–8) | Rows missing fields, or verification not named (4–6) | Missing AI Research Ledger (scored 0, response returned) (0–3) |

Your score does not depend on whether your colleagues' packages reproduce. It
depends on how well you tested them.

**Hard caps (a single failure caps the row in that response, regardless of the rest):**

- **A verdict not backed by a run**, meaning numbers copied from the poster rather
  than printed by your rerun, scores *The cold run* and *The reproduction table*
  at Beginning.
- **An unreported repair**, meaning you changed the package to make it run and did
  not list the change as a workaround, caps *Verdict and claim boundary* at
  Developing.
- **A missing AI Research Ledger entry** scores *AI Research Ledger* **0** and the
  response is **returned** until it is supplied.

**Revision:** not revision-eligible. M18 closes the term, so the responses you
submit are the responses that count.

## Penalties

- Late: −10 points per day on each late response, up to 3 days; the form closes
  after that (documented emergencies handled individually per Purdue policy).
- Asking an author how to run their package without my authorization: *The cold
  run* scores Developing at best in that response.
- Missing AI Research Ledger entry: *AI Research Ledger* scores 0 and the response
  is returned for completion before grading.

## Common Pitfalls

1. **The warm run.** Running a package in the session where your own project, or
   the previous package, is still loaded, so a library or a file the README never
   mentions is already there. Start from a fresh runtime, every time.
2. **The helpful fix.** You spot the broken path, correct it, and the run goes
   green. Good, and now it is a workaround, and it goes in Component 4. Unlisted,
   it turns a missing instruction into a false pass.
3. **The headline-only check.** The estimate matched, so you stopped. The interval
   is part of the result: compare it too.
4. **The verdict on the finding.** "I don't think this effect is real" is a
   different question. Reproduction asks whether the numbers come back from the
   package; keep any doubt about the claim itself for the claim-boundary note.
5. **The rushed third package.** The last package gets the same cold run and the
   same full table as the first. Pace yourself across the week.

---

*Previous: [M17 — Reproducible Package and Your Own Cold Run](milestone_17_package_and_cold_run.md)
— the package you built and ran yourself · This is the last milestone in the
chain.*
