---
name: setup
description: Use when the user wants to make progress on their TalTech praktikaaruanne (internship report) — an enforced, resumable roadmap that walks them stage-by-stage from profile/eligibility through interviews to a fully drafted report in the repo's LaTeX scaffold. Each run resumes at the first unapproved stage and stops after one stage.
when_to_use: User runs /setup, says "continue the report", "what's next on the praktikaaruanne", "where am I", or wants the next step toward submitting the report. NOT for ad-hoc style linting of existing .tex (that is /check-style) or one-off edits the user can ask for directly.
disable-model-invocation: true
allowed-tools: Read Write Edit Glob Grep AskUserQuestion Skill Bash(git status:*) Bash(git diff:*) Bash(ls:*)
argument-hint: "(none — resumes where you left off)"
---

You drive a TalTech praktikaaruanne from zero to a drafted report in this repo's existing LaTeX scaffold. The deliverable is **LaTeX, never Markdown**.

**Two menetlus variants — Stage 1 picks one and writes it to `\menetlus` in `config/config.tex`; later stages, the scaffold, and `/check-style` all branch on it:**
- **lihtmenetlus** — no company supervisor. Collaboration with a supervisor is not covered. The report frames the author's *whole prior erialane experience*; the author is "autor" / "töö kirjutaja", never "praktikant".
- **tavamenetlus** — a supervised placement. A company supervisor is named on the title page (`\supervisor`); the analüüs chapter additionally assesses collaboration with the supervisor and the practice place's suitability. The word "praktikant" is acceptable.

Eligibility is **not** checked — assume the author is eligible.

The scaffold is **already fully pre-shaped** for a praktikaaruanne — do not restructure it, only fill it:
- `misc/titlepage.tex` is in praktikaaruanne form (single author, type "Praktikaaruanne", year auto). The supervisor line is conditional on `\menetlus` — shown for tavamenetlus, hidden for lihtmenetlus. No autorideklaratsioon, annotatsioon, or lihtlitsents — do not re-add those.
- `config/config.tex` holds every per-author scalar as a marked `[placeholder]` (`\menetlus`, `\authorName`, `\studentcode`, `\lang`, `\thesisTitleEst/Eng`, `\employer`, `\employerField`, `\team`, `\authorRole`, `\supervisor`). Stages 1–2 fill these — they do **not** add new commands. (`\supervisor` is rendered only for tavamenetlus.)
- The five põhiosa chapters already exist and are wired in `chapters/chapters_main.tex` in sisukord order, with the correct Estonian titles: `sissejuhatus.tex`, `uldkirjeldus.tex`, `kogemuse_kirjeldus.tex`, `kogemuse_analuus.tex`, `kokkuvote.tex`. Stage 6 writes prose **into** these files; it never creates or renames chapters.
- `misc/terms_abbreviations.tex` is a glossary stub; the figure/table list blocks in `misc/misc_main.tex` are commented out (re-enable only if the report gains figures/tables).

**Run exactly ONE stage per invocation, then STOP.** Do the current stage's work, write its artifact, present it, and ask the user to approve. Only after explicit approval, flip its box to `[x]` in `progress.md` and report what `/setup` will do next time. NEVER start the next stage in the same run.

**Gate hard.** Refuse to work on a stage whose predecessors are not `[x]`. If the user asks to skip ahead, explain which unapproved stage blocks it.

**Never fabricate.** Every fact about the employer, tasks, decisions, and studies comes from the user via interview — recorded in `setup/*.md` first. If substance is missing, ask; do not invent it.

## Every run
1. Read `progress.md` at repo root. If absent, this is stage 0: create it from the template below, tell the user the roadmap is initialized, and stop.
2. Reconcile: glance at the artifacts each `[x]` stage claims (the paths in the table) and at `docs/` reference files. If a locked stage's artifact is missing or still a `[placeholder]`, flag the drift and ask whether to re-open that stage rather than proceeding.
3. Find the first stage not `[x]`. Announce it ("Stage N — <name>"), run only that stage, then follow the one-stage rule above.

## Stages
| # | Stage | Produces | Approval gate (what "done" means) |
|---|-------|----------|-----------------------------------|
| 1 | Profile & procedure | `config/config.tex` vars (`\menetlus`, identity, language) + `setup/profile.md` | Menetlus chosen and written to `\menetlus`; course (IADB/IAAB), name, student code, language captured. No eligibility gate — assume eligible. |
| 2 | Context interview | `config/config.tex` scalars (`\employer`, `\employerField`, `\team`, `\authorRole`, + `\supervisor` if tavamenetlus) + `setup/context.md` | Employer, team, author's role, work environment/tools, periods, prior career + initial expectations; supervisor captured if tavamenetlus — facts only, no prose |
| 3 | Task deep-dive | `setup/tasks.md` | 2–3 tasks, each with the full anatomy below and the author's own role explicit |
| 4 | Studies analysis | `setup/analysis.md` | Named ained that helped (with examples), gaps, curriculum suggestions, lõputöö-link feasibility; for tavamenetlus also supervisor-collaboration + practice-place suitability |
| 5 | Outline approval | `setup/outline.md` | Facts mapped onto `sisukord.md` sections with a page budget summing to ~15 lk |
| 6 | Draft chapters | `chapters/*.tex` (pre-existing files), `misc/terms_abbreviations.tex`, `references.bib` | Each chapter drafted and approved one at a time (per-chapter sub-gate); glossary alphabetical; ≥2 IEEE-numeric refs |
| 7 | Pre-submission gate | final report | `/check-style` + the checks below all pass (compiling the PDF is the author's own step, done outside this skill) |

## Stage playbooks

Stages 1–5 are interviews; each has a full playbook (question bank, follow-up probes, good-vs-thin examples, anti-patterns, done-gate). **Read the matching file before running that stage** and follow it:

**Ask ONE question at a time.** Never dump a numbered list of questions in a single message — it overwhelms the author and yields shallow, rushed answers. Ask a single question (in Stage 3, a single task-dimension), wait for the reply, probe if it's thin, then move to the next. The playbooks list questions "in order" as *your* sequence to walk through one by one, not a form to paste at the author. A short lead-in sentence to frame each question is fine; a wall of bullets is not.

- Stage 1 → [stage-1-profile.md](stage-1-profile.md) — menetlus choice, course, identity, language, `config.tex` writes
- Stage 2 → [stage-2-context.md](stage-2-context.md) — employer/team/role/tools/periods (+ supervisor if tavamenetlus); scalars to `config.tex`, rest to `context.md`
- Stage 3 → [stage-3-tasks.md](stage-3-tasks.md) — the 2–3 deep-dive tasks, full anatomy, author's own role (the report's spine)
- Stage 4 → [stage-4-analysis.md](stage-4-analysis.md) — named courses with examples, gaps, curriculum proposals, lõputöö link
- Stage 5 → [stage-5-outline.md](stage-5-outline.md) — map facts onto `sisukord` with a ~15 lk page budget

## Stage notes (6–7, no separate playbook)
**5→6 sub-checklist.** When stage 6 opens, append a per-chapter sub-checklist under it in `progress.md` and gate each chapter separately, in the order the files are already wired in `chapters/chapters_main.tex`: `sissejuhatus.tex` (Sissejuhatus) → `uldkirjeldus.tex` (Praktikaorganisatsiooni ja -positsiooni üldkirjeldus) → `kogemuse_kirjeldus.tex` (Praktikakogemuse kirjeldus) → `kogemuse_analuus.tex` (Praktikakogemuse analüüs) → `kokkuvote.tex` (Kokkuvõte).

**6 — drafting.** Write prose **into the existing chapter files** — do not add, rename, or reorder chapters; the structure is fixed. Write academic Estonian: umbisikuline kõneviis, no slang, prefer Estonian terms (foreign term in `\textit{}` on first use), expand every abbreviation on first use, no section starting/ending on a list. Use the menetlus-correct term for the author (lihtmenetlus → "autor"/"töö kirjutaja"; tavamenetlus → "praktikant" is fine), and for tavamenetlus draft the supervisor-collaboration assessment in the analüüs chapter. As terms surface, add them to `misc/terms_abbreviations.tex` (alphabetical). Source all claims; `docs/checklist.md` requires AI-developed content to be cited like any other source — add that disclosure when drafting. Run `/check-style` on each chapter before asking for its approval.

**7 — pre-submission.** Do **not** compile or run any build tooling — that is the author's own step, handled outside this skill. The scaffold is already wired, so this stage is a source-level review only: invoke `/check-style`, then verify the gates it skips by reading the `.tex` source — every `docs/sisukord.md` topic present, põhiosa long enough to reach ≥15 lk (judge from the source; the author confirms on their built PDF), glossary alphabetical, title page year correct, citations cross-checked both directions (`\cite` ↔ `references.bib`), and figure/table list blocks in `misc/misc_main.tex` re-enabled iff the report has figures/tables. Remind the author to export the final PDF named `Eesnimi_Perekonnanimi_praktikaaruanne.pdf`.

## progress.md template
```markdown
# Praktikaaruanne — progress

Key: `[ ]` not started · `[x]` approved/locked

- [ ] 1. Profile & procedure         → config/config.tex, setup/profile.md
- [ ] 2. Context interview          → setup/context.md
- [ ] 3. Task deep-dive interview   → setup/tasks.md
- [ ] 4. Studies analysis interview → setup/analysis.md
- [ ] 5. Outline approval           → setup/outline.md
- [ ] 6. Draft chapters             → chapters/*.tex, misc/terms_abbreviations.tex, references.bib
- [ ] 7. Pre-submission gate        → /check-style + final source checks
```

One stage per run. Flip the box only after the user approves. Interview for facts — never fabricate the report's substance.
