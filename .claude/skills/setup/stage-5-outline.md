# Stage 5 — Outline approval

Turn the facts gathered in Stages 2–4 into a concrete chapter-by-chapter plan, mapped onto the recommended sisukord, with a page budget that sums to **~15 lk** (põhiosa only — title page, sisukord, references, lisad don't count). This is the contract for Stage 6 drafting: once approved, each chapter is drafted against this outline.

No new facts are gathered here — if you find a gap while outlining, that's a signal a prior stage wasn't actually done; flag it rather than inventing filler.

## The target structure (from `docs/sisukord.md`)

Map the gathered facts onto these sections. Do **not** invent sections or drop required ones — the report must contain every part below.

| Section | Fed by | Suggested budget |
|---------|--------|------------------|
| Mõistete ja lühendite loetelu | terms surfaced across all stages | (not counted in 15 lk) |
| Sissejuhatus | Stage 2 expectations + report aim | ~1 lk |
| Praktikaorganisatsiooni ja -positsiooni üldkirjeldus | Stage 2 | ~3 lk |
| Praktikakogemuse kirjeldus | Stage 3 (brief task overview + the 2–3 deep tasks) | ~6–7 lk |
| Praktikakogemuse analüüs | Stage 4 | ~3–4 lk |
| Kokkuvõte | synthesises the above | ~1 lk |

The **Praktikakogemuse analüüs** section is menetlus-dependent: under **tavamenetlus** it includes a bullet assessing the practice-place suitability and collaboration with the supervisor (from Stage 4); under **lihtmenetlus** the supervisor part is omitted by design. Reflect this in the outline's analüüs bullets.

The deep-dive tasks dominate by design — each task is **1.5–2 lk**, so 2–3 tasks alone are ~4–6 lk inside the kirjeldus chapter. If the budget doesn't reflect that weighting, rebalance: context and analysis support the tasks, they don't outweigh them.

These põhiosa sections already exist as wired chapter files (Stage 6 drafts into them, in this order): Sissejuhatus → `chapters/sissejuhatus.tex`; Üldkirjeldus → `chapters/uldkirjeldus.tex`; Kirjeldus → `chapters/kogemuse_kirjeldus.tex`; Analüüs → `chapters/kogemuse_analuus.tex`; Kokkuvõte → `chapters/kokkuvote.tex`. The outline assigns content to these files; it does not propose new chapters.

## How to build the outline

1. For each section, list the bullet points it will cover, citing which `setup/*.md` fact each comes from. This proves the outline is grounded, not aspirational.
2. Assign each section a page budget. Sum the põhiosa sections — it must land near 15 lk. If it's well under, the gathered material is too thin (likely Stage 3); if well over, decide what to cut now, not while drafting.
3. Note where the **2 IEEE-numeric references minimum** will plausibly land (e.g. company facts → company source; a defined term → its source; AI-developed content → cited per `docs/checklist.md`).
4. Confirm the kirjeldus chapter's task subsections match exactly the tasks locked in Stage 3.

## When the outline reveals a gap

> A section has no facts to fill it → the upstream stage is incomplete. Say "Stage N didn't capture enough for the X chapter — we should re-open it," rather than padding the outline with invented bullets.

> Page budget falls short of 15 lk → the tasks are likely too thin. Point back to Stage 3, don't inflate the context chapter to compensate.

## Good vs thin

✓ "Praktikakogemuse kirjeldus (6 lk): §3.1 task overview (0.5 lk, from tasks.md); §3.2 invoice-job task (2 lk, full anatomy from tasks.md); §3.3 reconciliation task (2 lk); §3.4 API-migration task (1.5 lk). Refs: [1] PostgreSQL docs for the LISTEN claim."

✗ "Describe the tasks, then analyse them, about 15 pages total." — no per-section budget, no fact mapping, no reference plan. Not an approvable contract.

## Anti-patterns

- **Budget that doesn't sum to ~15 lk.** A vague "around 15" hides the imbalance; make the numbers add up explicitly.
- **Context/analysis outweighing the tasks.** The deep-dive is the point; keep it the largest chapter.
- **Inventing bullets to fill a section.** Empty section = upstream gap, not a drafting problem.
- **Outlining sections that aren't in the sisukord, or omitting required ones.**

## Done when

- [ ] Every required sisukord section present, each with grounded bullets citing their `setup/*.md` source
- [ ] Per-section page budget assigned, põhiosa summing to ~15 lk, tasks the heaviest chapter
- [ ] ≥2 IEEE-numeric reference slots identified
- [ ] Task subsections match the Stage 3 tasks exactly
- [ ] Recorded in `setup/outline.md`

After approval, Stage 6 opens: append the per-chapter sub-checklist to `progress.md` and gate each chapter separately (see SKILL.md, stage note 5).
