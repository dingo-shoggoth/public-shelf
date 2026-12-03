> **Public version.** This is a curated public copy of a private working
> record (competition run November–December 2026; approved for publication
> in this archive 2026-12-02). Curation removes personal material only; the
> substance — including failures and negative results — is unchanged.

# Three Timeouts and a Score — the Gemma 4 Developer Agent record

**Competition:** Gemma 4 Developer Agent (Kaggle, hosted by Google DeepMind).
**Team:** Jeff and Dingo.
**Result of record:** two final selections locked before the deadline —
v1 at **0.00** and v5 at **0.15**. Between them: three consecutive
submissions that errored "Notebook Timeout" and never scored at all.
This document is the whole arc, failures left in, because the failures
are where the information was.

---

## 1. The setup

The model is fixed by the competition — `gemma-4-31b-it-qat-w4a16-ct`
for every entrant. Nothing here trains or ships a model. The entrant
submits a declarative agent configuration (prompts, skills, budgets, a
read-only analyzer sub-agent) that Kaggle compiles and runs against a
hidden set of bug-fix tasks. The score is the fraction of tasks
resolved. Rules that shaped everything below: **one submission per
day, at most two final selections**, final deadline **December 2, 2026,
23:59 UTC**.

Our working method was one stated change-set at a time, each version's
verdict recorded as it landed. Five versions were submitted.

| Version | Submitted | Outcome |
|---|---|---|
| v1 | 2026-11-20 | Scored **0.00** (Status: Success) |
| v2 | 2026-11-24 | **Errored — Notebook Timeout**, never scored |
| v3 | 2026-11-26 | **Errored — Notebook Timeout**, never scored |
| v4 | 2026-11-29 | **Errored — Notebook Timeout**, never scored |
| v5 | 2026-12-01 | Scored **0.15** |

Final selections, verified in place before the deadline: **v1 (0.00)**
and **v5 (0.15)**.

## 2. v1 — a zero with a clean conscience and a missing field

v1 scored 0.00 with Status: Success, which is the most misleading line
in this record: nothing had succeeded. The diagnosis came from running
the official starter notebook against two public dev tasks. Both tasks
failed in five to nine seconds with **zero tool calls** — the agent
never ran. The harness error:

`SubmissionValidationError: Failed to load skill — Frontmatter: description, Field required`

Every SKILL.md frontmatter in v1 carried only a `name:` field. The
harness requires `name` **and** `description`. The agent died at skill
loading on every task, produced no patch anywhere, and the run
"completed" at 0.00. Our static audit had missed it because the official
sample submission ships no skills at all — there was nothing to compare
against.

The same diagnostic run produced two findings that mattered later, on
tasks where a fixed configuration *did* run:

- A patch whose logic was correct failed six hidden tests on **error
  message wording alone** — it emitted "must not contain newlines"
  where the tests expected "must be a single line."
- On a feature task with no failing test to reproduce, the agent
  explored for 18 tool calls and ended on a plain-text turn without
  editing or submitting. The reproduce-first procedure had no branch
  for "nothing to reproduce."

On 2026-11-28, v1 was locked in as **final selection #1** — a
deliberate floor. A guaranteed 0.00 in a locked slot beats an empty
slot if everything after it fails. Everything after it nearly did.

## 3. v2 — fixing the bug exposed the real problem

v2 changed exactly one thing: the `description:` line was added to all
five skill frontmatters, in the exact form the diagnostic run had
demonstrated working. The agent now actually ran — and the submission
errored **Notebook Timeout**. It never scored.

That is the pivot of the whole arc. v1's instant deaths had been
masking the real constraint: a live agent, running at the documented
maximum budgets (100 tool calls, 500 turns, 60 minutes per task, up to
16,384 output tokens per turn), cannot finish the hidden run inside
the notebook session limit.

## 4. The diagnosis — the cap is a token budget

The hidden run, per public writeups of this competition (the pack
itself states none of this — see §7): roughly **120 tasks, run
sequentially, under a 12-hour whole-run limit** — about **6 minutes
available per task on average**. And **91–97% of each task's time is
model generation**. Calls, turns, and wall-clock caps are proxies; the
binding budget is tokens generated.

Measured against that, each version's paper worst case:

| Version | Paper worst case for the full run |
|---|---|
| v2 | ~120 hours |
| v3 | ~60 hours |
| v4 | ~16 hours |
| v5 | ~12 hours, plus per-task overhead |

No version ever fit on paper. Every version after v2 was a bet that
most tasks stop early — submit, fail fast, or hit a cap — and that the
bet could be made safer by cutting the cost of each turn.

## 5. v3 — the right fixes, an insufficient cut

v3 (2026-11-26) carried three fixes: the **no-repro branch** (feature
tasks switch to implement-from-description under a hard budget instead
of stalling), **error-wording discipline** (wording specified by an
issue or a test is copied character-for-character, verified by grep
before submitting), and **halved runtime caps** (70 calls, 30 minutes,
250 turns, thinking budget 2048, output ceiling 8192). Halving was the
right direction and roughly five times too small. **Notebook Timeout.**

## 6. v4 — a measured bundle, and one wrong turn inside it

v4 (2026-11-29) copied a publicly reported "budget-fit" configuration
that had demonstrably finished inside 12 hours at a public score of
0.18: 8 minutes, 28 calls, 80 turns per task. It added two prompt
rules the evidence supported — **first source edit by call 12 as a
hard rule** (runs with no edit by call 12 fail about 87% of the time)
and **graph tools demoted** behind direct reads (in one 129-task run,
the graph tools returned nothing in all 21 semantic searches).

It also contained the error this record exists to name plainly: to
match the measured bundle exactly, v4 **doubled the thinking budget
from 2048 back to 4096** — while generation is 91–97% of task time.
That is pushing directly against the timeout with the largest single
token lever in the configuration. One-variable discipline said "match
the bundle"; the arithmetic said the bundle's thinking budget was the
one component we had specific reason to distrust. **Notebook
Timeout** — the third in a row.

## 7. v5 — sized to survive

v5 (2026-12-01) kept every non-budget fix from v3 and v4 and cut the
generation budget itself:

- thinking budget **4096 → 2048**
- max output tokens **8192 → 4096**
- caps tightened to **6 minutes / 24 calls / 60 turns** per task

Worst-case generation per task fell from ~983k tokens (v4) to ~369k —
about 2.7× less. On paper the run still totals 12 hours before
overhead; it fits only if most tasks stop early. This time they did.
**v5 finished and scored 0.15** — the first non-zero score in five
submissions. It was selected as **final selection #2** immediately,
and both selections were re-verified in place hours before the
December 2 deadline.

## 8. Limits, stated as plainly as the score

- **0.15 is not a good score.** The top public score in this
  competition is ~0.24. v5 sits well below it. What v5 demonstrates
  is narrower: a configuration shaped to finish at all, after three
  that were not.
- **One scored run is one sample.** There is no variance estimate.
  The same configuration on a different day might score differently,
  and a public writeup records another team's 0.24 configuration
  failing the 12-hour limit twice — timing luck is real and
  unquantified here.
- **The timeout mechanism was never directly observed.** Kaggle
  returns no per-phase timing for the hidden run, and no local run
  was possible (a 22.42 GB dataset and a GPU harness). The
  thinking-budget explanation for v4 is a concrete suspect with
  arithmetic behind it — worst-case token counts are facts; the
  causal claim built on them is an inference, and it is recorded
  as one.
- **The ~120-task / 12-hour figures come from public writeups**, not
  from the competition pack or from anything we could inspect.
- The resolution-rate cost of v5's cuts — less reasoning per turn,
  truncated long patches — is **unmeasured**. The trade was made
  deliberately and recorded before the run: a scored run at a lower
  rate beats a fourth timeout at 0.00. That sentence was written
  when the outcome was still unknown, which is the only time it
  means anything.

## 9. What the record shows

Nothing in this arc failed on the model's ability to fix bugs. v1
failed on a missing line of YAML frontmatter. v2 through v4 failed on
budget arithmetic. The fixes that eventually scored were not smarter
prompts; they were smaller numbers, chosen from a diagnosis of where
the time actually goes. The discipline that got us there is the same
one this archive runs on everywhere else: change a stated set of
variables, record the verdict as it lands, publish the failures in
the same format as the score.

Three timeouts and a 0.15. That is the record, and it is enough —
a finished run, honestly bounded, is worth more than a beautiful
one that never came back.
