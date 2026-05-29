# Stage 4 — Studies analysis

Connect the practice back to the curriculum: which courses demonstrably *helped*, where studies fell short, what the author would change in the õppekava, and whether the practice could seed a lõputöö. This feeds the "Praktikakogemuse analüüs" chapter — the second pillar the committee weighs, after the task deep-dive.

The committee explicitly wants **named courses with concrete examples**, not a generic "my studies were useful." Curriculum-change proposals are not mandatory but are **strongly invited** — push for at least one.

## Ask the author

**First, surface the course catalog.** Before asking which courses helped, point
the author to `docs/eeldusained/` — it holds the ainekava for the prerequisite
courses, and per [`docs/eeldusained/README.md`](../../../docs/eeldusained/README.md)
they can add **any** other course that helped (incl. electives) by copying its
ainekava from ÕIS into that folder. Offer this first: it jogs their memory about
courses they'd otherwise forget and lets them cite a course's actual aims/outcomes
rather than paraphrasing. Then run the questions below.

**Courses that helped**
- Which specific ained (by name/code) did you actually draw on during the tasks from Stage 3?
- For each: *how* did it help — tie it to a concrete moment. ("ICA0005 taught me normalisation, which is why I spotted the redundant recomputation in the invoice task.")
- Prefer linking to the Stage 3 tasks — that makes the analysis concrete and coherent rather than abstract.

**Gaps**
- Where did you feel under-prepared? What competency did the work demand that studies hadn't built?
- Be specific: not "I needed more practice," but "no course covered CI/CD pipelines, which every task assumed."

**Curriculum suggestions** (invited, not required — but try to land one)
- Given those gaps, what would you change — course order, emphasis, methodology, added/dropped content?
- Frame as a constructive proposal, not a complaint.

**Practice-place suitability & supervisor (tavamenetlus only)**

Per `docs/sisukord.md`, the analüüs chapter includes a "hinnang valitud praktikakoha sobivusele praktikaaine eesmärkide täitmiseks ja koostööle juhendajaga". The supervisor-collaboration half is covered **only under tavamenetlus** — for lihtmenetlus it is explicitly omitted, so skip this block entirely.

- How well did the chosen practice place suit the praktikaaine's goals — did it give you the kind of work and growth the course intends?
- How did the collaboration with your company supervisor (captured in Stage 2) go — guidance, feedback, autonomy you were given? Concrete, not "it was good."

**Lõputöö linkage**
- Could any of the Stage 3 tasks/projects grow into a lõputöö?
- Has there been any conversation with the employer/a supervisor about that?
- Honest "no, because…" is a valid, complete answer — don't manufacture feasibility.

## When the answer is filler

> "My studies were very useful." → which course, on which task, doing what exactly? A name without an example doesn't count.

> "Everything was fine, no gaps." → think about the moments you had to learn something from scratch on the job — what was it, and should a course have covered it?

> "Maybe it could become a thesis." → on what specific angle? What would the research question be? If there's nothing concrete, "no clear link" is the honest answer.

## Good vs thin

✓ "ICD0001 (algoritmid) directly shaped the incremental-computation choice in task 1 — I recognised it as a classic recompute-vs-cache trade-off. Gap: nothing in the curriculum covered observability/monitoring, yet every task needed it; I'd add a module on production operations after ICA0007. Lõputöö: the reconciliation engine from task 1 could become a thesis on consistency in append-only billing systems — I've raised it informally with my lead."

✗ "Many courses helped and I think the curriculum is good overall." — no names, no examples, no proposal, no thesis angle. Fails the committee's explicit expectation.

## Anti-patterns

- **Course names with no example.** A list of ained is not analysis; each needs a concrete tie to the work.
- **Generic praise / generic complaint.** "Studies were useful" and "studies were useless" are equally empty. Specificity is the whole point.
- **Skipping the curriculum proposal.** It's invited and cheap to earn marks on — don't let the author wave it off without trying.
- **Manufacturing a lõputöö link.** If there's no real angle, say so. A forced link reads as filler.

## Done when

- [ ] Specific courses named, each with a concrete example tying it to the work (ideally to Stage 3 tasks)
- [ ] Gaps identified concretely
- [ ] At least one curriculum-change suggestion attempted (or a clear reason none applies)
- [ ] (tavamenetlus) Practice-place suitability and supervisor-collaboration assessed concretely; (lihtmenetlus) skipped by design
- [ ] Lõputöö-linkage feasibility assessed honestly, including any employer/supervisor conversation
- [ ] Recorded in `setup/analysis.md`

→ next: [stage-5-outline.md](stage-5-outline.md)
