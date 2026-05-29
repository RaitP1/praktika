# Stage 3 — Task deep-dive

This is the **heart of the report.** The grading committee is not checking that the author gained experience — it checks that the author can *analyse* that experience in the light of their studies: justify decisions, weigh alternatives, and assess outcomes. The whole report is judged on the 2–3 tasks captured here. Get these thin and the report has no spine.

Capture **2–3 tasks**, each with the full anatomy below. Each task should later support **1.5–2 pages** of analysis, so the raw material here must be rich. **Refuse to advance until each task is concrete on every dimension** — especially the author's own role.

## Task anatomy — ask in this order, per task

**One dimension per message.** Do not present all eight at once — that produces a shallow info-dump. Ask dimension 1, wait for the answer, probe until it's concrete, then ask dimension 2, and so on. Walk the author through the anatomy one step at a time; the numbered list below is your sequence, not a questionnaire to hand over.


1. **Lähteülesanne** — what was the *actual problem*? State it as a problem, not as the solution. ("Reports timed out for large accounts," not "I added caching.")
2. **Alternatives weighed** — what other approaches were on the table? There is almost always more than one. If the author says "none," probe: what would the naive approach have been, and why was it rejected?
3. **Why this approach** — the reasoning that selected the chosen path over the alternatives. This is where studies-knowledge shows; press for it.
4. **Problems and why they arose** — what went wrong, and the *root cause*, not just the symptom.
5. **Methods used** — concrete techniques, tools, patterns, sources consulted to solve it.
6. **Outcome** — what shipped, and how it's measured/judged. Numbers if any.
7. **Retrospective** — what they'd do differently in hindsight. ("Nothing" is a thin answer — probe.)
8. **The author's OWN role** — exactly which decisions and actions were *theirs*, distinct from the team's. This is non-negotiable (see below).

## The author's role is the make-or-break dimension

The single most common reason these reports lose marks: the reader cannot tell whether a decision was the author's or the team's. Every "we decided" must resolve to who actually decided.

> "We decided to use method X for this." → **Stop and probe:** was that *your* decision, the team's, or handed to you? What did *you* specifically contribute to that choice?

If a task turns out to be something the author merely watched happen, it is a weak choice for the deep-dive — suggest swapping it for one where the author drove decisions.

## When the answer is filler

> "I fixed some bugs." → which bug? What was the root cause? What did *you* decide to do about it, and why that and not something else?

> "I used the best tool for the job." → which tool, and what made it best *here* — what did you compare it against?

> "It went fine, no real problems." → no non-trivial task is frictionless. What slowed you down, what did you misjudge first, what did you learn mid-way?

> "The team built it." → and your part was…? Drill until the author's individual contribution is explicit.

## Good vs thin

✓ "Lähteülesanne: nightly invoice job took 6h and missed the billing window. I considered (a) parallelising the existing job, (b) moving to incremental computation. I chose incremental because the data was append-only, so recomputation was wasteful — I'd seen this trade-off in ICA0005 (andmebaasid). Problem: incremental state drifted after manual corrections; root cause was an un-versioned correction path. I added a reconciliation pass. Outcome: 6h → 12min. In hindsight I'd have versioned corrections from the start."

✗ "I optimised the invoice job and made it much faster using better methods." — no problem statement, no alternatives, no reasoning, no role, no measurable outcome. Unsalvageable as analysis material.

## Anti-patterns

- **Solution-first lähteülesanne.** If the "problem" is phrased as the fix, the alternatives section collapses. Always recover the underlying problem first.
- **Letting a task close on filler.** Thin answers → keep asking. A half-filled anatomy is not a passed dimension.
- **Three shallow tasks over two deep ones.** Better to drop to two rich tasks than carry a third the author can't analyse. Quality over count.
- **Team narrative.** If after probing the author's role is still "the team did it," the task is wrong for this purpose.
- **Question-dump.** Listing all eight dimensions in one message. Ask one at a time — the author can only answer one well at a time.

## Done when

- [ ] 2–3 tasks chosen
- [ ] Each has all 8 anatomy dimensions concrete (no placeholders, no filler)
- [ ] Each task's author-own-role is explicit and distinct from the team's
- [ ] Each task is rich enough to sustain ~1.5–2 pages of later analysis
- [ ] Recorded in `setup/tasks.md`

→ next: [stage-4-analysis.md](stage-4-analysis.md)
