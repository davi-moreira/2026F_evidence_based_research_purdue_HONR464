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
Undergraduate Research Expo poster session (required)**, and closes here, with a
colleague's results reproduced by you. Every milestone also appends at least one
row to your **AI Research Ledger** — the running record of what you handed to AI
and how you checked it. Milestone weights live in
[Final Project — Grading and Project Modes](final_project_grading_and_project_modes.md);
instructions and rubrics live one page per milestone, like this one.

In M17 you packaged your own work and ran it cold yourself, and you labelled that
run honestly: **"solo proxy; external cold run pending."** This milestone is the
external cold run. You become the stranger for a colleague: you take the package
they submitted and try to obtain their results from their data, their code, and
their written instructions alone. Someone else does the same for you. It is
**the last milestone in the chain**, and its 100-point score is one of the
eighteen averaged inside Final Project's **Milestone Deliverables** component.

---

## How the assignment works

- **After the M17 deadline, I assign you one colleague's submitted M17 package.**
  You receive it on Brightspace on **Monday, December 7**. Nobody reproduces
  their own package, and wherever the roster allows it, the person you reproduce
  is not the person reproducing you.
- **You work from the written instructions alone.** Do not ask the author how to
  run it. Every place you would have asked is a finding, and it goes in your
  report. If the package will not run at all, record exactly where it stopped
  and write to me: I can authorize one question to the author, and you log it as
  such.
- **AI help is optional.** You may use your AI assistant, or the GenAI Studio
  **Reproducibility Auditor**, to explain an error message, read unfamiliar code,
  or work out how to install a missing library. You may also do the whole run
  without AI. Either way, the judgments stay yours (see Component 5).
- **Respect the package's permissions.** Use your colleague's data and code only
  for this reproduction. Do not copy, share, or post any of it, and delete your
  local copies once you submit. If the package ships an access recipe instead of
  the data, follow the recipe. If the data cannot reach you at all, reproduce
  every step the package lets you run, and record the boundary: that is a
  property of the package, not a failure of yours.
- **Your report goes to the package's author as feedback.** It does not set their
  grade: I score their M17 myself. Write it as a careful colleague would, specific
  about what broke and generous about what worked.

---

## What to Submit

Due: **Friday, December 11, 11:59 PM.**

| # | File | Description |
|---|---|---|
| 1 | **`lastname_m18.pdf`** on Brightspace → Assignments → M18 | Your **reproduction report**, in this order: the setup record (Component 1), the reproduction table (Component 2), the stalls and workarounds ranked by threat (Component 3), the verdict and claim-boundary note (Component 4), this milestone's **AI Research Ledger** rows (Component 5), and the dossier line (Component 6). As an appendix, the printed rerun: the notebook you ran, with its outputs visible, so the values your table cites can be checked. |

There is no carry-forward record in this milestone: it collects your work on a
colleague's package, not the next step on your own.

---

## Purpose

A result a reader believes but cannot rerun is half a claim. In M17 you built the
other half for your own work, and you tested it yourself. But you carry every
undocumented step in your head, so your own run could not show what a stranger
would miss. This milestone supplies the stranger.

**Reproduction** means obtaining the same result from the same data and the same
code, following only the written instructions. It is not **replication**, which
gathers new data and asks whether the finding shows up again. You are not judging
whether your colleague's finding is true about the world. You are judging whether
their numbers come back from their package.

**Reproduce the uncertainty, not only the point estimate.** If the interval,
standard error, or sensitivity range does not come back, the result has not
reproduced, however well the headline number matched.

> **A question that often comes up here:** *"What if my colleague's package fails?
> Do I lose points?"* No. A package that does not reproduce is a finding, and
> finding it is exactly the job. You are scored on the quality of your
> reproduction: how cold the run was, how carefully you compared, how precisely you
> located what broke. An honest "this did not reproduce, and here is where it
> stopped" can earn full marks. A "reproduced" that you did not actually rerun
> cannot.

---

## Components

### 1. The setup record

Before you run anything, record what you received and where you ran it: whose
package it is, its version or manifest date, what it contains (notebook, data or
access recipe, environment record, README, licence and permissions note, decision
log, claim-to-evidence table), and anything listed in the manifest that is
missing. Then record the environment: a **clean environment**, meaning a fresh
session with nothing left over from your own work, such as a brand-new Colab
runtime. Note the date and roughly how long the run took.

### 2. The reproduction table

Run the package from the top, following its README and nothing else. Then build
one table with a row for **every number on your colleague's poster** and in their
claim-to-evidence table:

| Number (as printed on the poster) | Where it appears | Value the rerun printed | Uncertainty on the poster | Uncertainty the rerun printed | Verdict |
|---|---|---|---|---|---|
| the estimate or count | figure, table, or sentence | the value from your run | interval, SE, or range | from your run | matched / not matched / could not run |

State your tolerance once, above the table. With a fixed seed, a reproduced number
should match to the precision printed on the poster; say so if you accepted
anything looser, and why. Keep **could not run** separate from **not matched**:
the first is a gap in the package, the second is a number that came back
different.

### 3. Stalls and workarounds, ranked by threat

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

### 4. The verdict and the claim-boundary note

Give one of four verdicts, and defend it from your table in one paragraph:

- **Reproduced**: every number and its uncertainty came back within your
  tolerance, from the written instructions alone.
- **Reproduced after documented workarounds**: the numbers came back, but only
  after steps the README did not give you (all listed in Component 3).
- **Partly reproduced**: some numbers came back and some did not, or some could not
  be run.
- **Not reproduced**: the headline number did not come back, or the package could
  not be run.

Label your run honestly: an **independent cold run** by you, of this package
version, on this date. Then add a short **claim-boundary note**: does the one-line
finding in your colleague's README say no more than the reproduced numbers and
their uncertainty support? If it says more, name the sentence and say what it
would need to read instead.

### 5. AI Research Ledger rows

AI help is optional, and the ledger rule is not. Every use of AI in this
reproduction gets a row in your **AI Research Ledger** (the eight fixed fields:
task delegated · tool used · prompt · output summary · decision · verification
method · remaining concern · responsible researcher), with the run or check that
tested the output against what actually happened. If you used no AI, write one
row that says so and names how you verified your table.

An assistant may explain an error, read code with you, or compare two columns of
numbers. It may not decide whether a number matched, write your verdict, or
quietly repair your colleague's package so that it runs: a repair you did not
report turns a failed reproduction into a false pass. **Only you can mark a row
matched, and only you sign the verdict.**

**A missing ledger is not a minor lapse.** A missing AI Research Ledger entry
scores the *Craft & AI Research Ledger* row **0**, and the submission is
**returned** for completion before it is graded.

### 6. Dossier line

End with one line recording what this milestone adds to your **Research Project
Dossier**: the reproduction report you wrote, filed beside your own M17 package,
and, when it reaches you, the report a colleague wrote on yours.

---

## Definition of Done

| Item | Specification |
|---|---|
| **Setup record** | Package identified with its version or manifest date; contents checked against its manifest; clean environment, date, and time recorded |
| **Cold run** | Made from the written instructions alone; no question to the author unless I authorized it, and then logged |
| **Reproduction table** | A row for every poster number, each with its uncertainty; tolerance stated; matched / not matched / could not run marked honestly |
| **Stalls and workarounds** | Every stall located and classed as a code defect or a missing instruction; every workaround listed, AI-suggested ones included; ranked by threat to the result |
| **Verdict** | One of the four, defended from the table; labelled an independent cold run; claim-boundary note present |
| **Printed rerun** | The notebook you ran, with outputs visible, attached as an appendix |
| **AI Research Ledger** | One row per AI-assisted step with its verification, or one row stating no AI was used |
| **Permissions** | Your colleague's data and code used only for this run and not shared; local copies deleted after you submit |
| **Dossier line** | Present |
| **Filename** | `lastname_m18.pdf` |
| **Location** | Brightspace → Assignments → M18 |

---

## Grading Rubric (100 points)

| Criterion | Exemplary | Proficient | Developing | Beginning |
|---|---|---|---|---|
| **The cold run** (25) | A genuinely cold run: clean environment, written instructions only, every step the package allows actually run, setup recorded in full (23–25) | Cold and complete; one part of the setup record thin (18–22) | Partly cold (leftovers from your own session, or steps skipped), or the setup record missing key parts (10–17) | No evidence the package was actually run (0–9) |
| **The reproduction table** (25) | Every poster number and its uncertainty compared with the value your run printed; tolerance stated; could-not-run kept separate from not-matched (23–25) | Complete; one row or one uncertainty compared loosely (18–22) | Headline numbers only, or uncertainty not compared (10–17) | No table, or values not from your own run (0–9) |
| **Stalls, workarounds and threat ranking** (20) | Every stall located and classed; every workaround listed, AI-suggested ones included; ranked by threat to the result; each with the line or change that would prevent it (18–20) | Complete; one item thin or the ranking loosely argued (14–17) | Stalls listed but not located, classed, or ranked (8–13) | No account of what broke or how you got past it (0–7) |
| **Verdict and claim boundary** (15) | One of the four verdicts, defended from the table; reproduction kept distinct from replication; honest independent-run label; a specific claim-boundary note (14–15) | Defensible; the claim-boundary note general (11–13) | Verdict stronger or weaker than the table supports (6–10) | No verdict, or a verdict the table contradicts (0–5) |
| **Craft & AI Research Ledger** (15) | Clear, on-format, on-time; printed rerun attached; ledger rows with verification for every AI-assisted step, or the no-AI row; dossier line present (14–15) | Minor format lapses; ledger complete (11–13) | Missing pieces, such as no printed rerun (6–10) | Missing AI Research Ledger (scored 0, submission returned) (0–5) |

Your score does not depend on whether your colleague's package reproduces. It
depends on how well you tested it.

**Hard caps (a single failure caps the row regardless of the rest):**

- **A verdict not backed by a run**, meaning numbers copied from the poster rather
  than printed by your rerun, scores *The cold run* and *The reproduction table*
  at Beginning.
- **An unreported repair**, meaning you changed the package to make it run and did
  not list the change as a workaround, caps *Verdict and claim boundary* at
  Developing.
- **A missing AI Research Ledger entry** scores *Craft & AI Research Ledger* **0**
  and the submission is **returned** until it is supplied.

**Revision:** not revision-eligible. M18 closes the term, so the report you submit
is the report that counts.

## Penalties

- Late: −10 points per day, up to 3 days; not accepted after (documented
  emergencies handled individually per Purdue policy).
- Asking the author how to run the package without my authorization: *The cold
  run* scores Developing at best.
- Missing AI Research Ledger entry: *Craft* scores 0 and the submission is
  returned for completion before grading.

## Common Pitfalls

1. **The warm run.** Running the package in the session where your own project is
   still loaded, so a library or a file the README never mentions is already
   there. Start from a fresh runtime, every time.
2. **The helpful fix.** You spot the broken path, correct it, and the run goes
   green. Good, and now it is a workaround, and it goes in Component 3. Unlisted,
   it turns a missing instruction into a false pass.
3. **The headline-only check.** The estimate matched, so you stopped. The interval
   is part of the result: compare it too.
4. **The verdict on the finding.** "I don't think this effect is real" is a
   different question. Reproduction asks whether the numbers come back from the
   package; keep any doubt about the claim itself for the claim-boundary note.

---

*Previous: [M17 — Reproducible Package and Your Own Cold Run](milestone_17_package_and_cold_run.md)
— the package you built and ran yourself · This is the last milestone in the
chain.*
