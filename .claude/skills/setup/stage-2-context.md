# Stage 2 — Context interview

Gather the context that lets a reader understand *where* the practice happened — employer, team, the author's role, the work environment, the periods, and the author's prior path and initial expectations. This feeds the report's "Praktikaorganisatsiooni ja -positsiooni üldkirjeldus" chapter and the opening of the analysis.

**Facts only — no prose.** You are filling `setup/context.md` with raw material, not drafting sentences. Resist the urge to write paragraphs; that is Stage 6.

**Two destinations.** The stable, single-value identifying facts go into `config/config.tex` as `\newcommand`s so every chapter references one source and a rename is one edit. Everything richer and descriptive stays in `setup/context.md`.

| Goes in `config.tex` (scalar, reused in text) | Stays in `context.md` (descriptive source material) |
|---|---|
| `\employer` — company name | products/services, market position |
| `\employerField` — tegevusala | rough size / employee count |
| `\team` — team/structure name | the per-period list (employer · environment · span) |
| `\authorRole` — the author's title | tools, methods, prior path, initial expectations |

Write the four commands into the **editable block above** the `DO NOT EDIT BELOW THIS LINE` marker in `config/config.tex` (the same block Stage 1 used), e.g.:

```latex
% Praktika context — single-sourced, referenced in chapters
\newcommand{\employer}{Example AS}
\newcommand{\employerField}{finantstarkvara arendus}
\newcommand{\team}{arvelduse backend-meeskond}
\newcommand{\authorRole}{tarkvaraarendaja}
```

If a value is genuinely not yet known, leave it as a clearly marked `[placeholder]` rather than guessing — the reconcile step in SKILL.md will flag it.

**Keep it proportional.** Context exists to frame the tasks, not to compete with them. The report's weight belongs on Stage 3 and Stage 4. A well-known employer needs only a sentence of introduction. If the author starts narrating company history, redirect: "What matters for the report is the context your tasks sat in — let's get the team and your role nailed down."

## Ask the author

Work through these; capture answers as terse facts (bullet fragments, not sentences).

**Employer & organisation**
- Where did you work, and what is the company's field (tegevusala)?
- Main products/services? Rough size (employee count, market position) — only as much as frames your role.
- If practice spanned **several employers/periods**, list each: employer, environment, span. (The checklist requires an overview of *all* periods even if the deep-dive tasks come from one.)

**Position & team**
- Which team/structure did you sit in, and how big was it?
- Your exact title and where you fit in that structure.

**Work environment & tools**
- Main tools, technologies, languages, platforms used day to day.
- Working methods/process — e.g. Scrum/Kanban, code review, CI/CD, on-call. Name them; detail comes later.

**Periods**
- Start/end dates of each period. Convert "last summer" → absolute dates.

**Prior path & expectations**
- Career/study path *before* this practice (one or two facts — this is the lihtmenetlus "senine erialane kogemus" thread).
- What you *expected* from the practice going in. Captured now because expectations-vs-reality is revisited in the Stage 4 analysis.

## When the answer is filler

> "It's a software company." → probe: what does it actually sell, to whom? What was your team responsible for within it?

> "I used the usual tools." → probe: name them. The reader cannot picture "usual."

> "I was a developer." → probe: backend/frontend/full-stack? On what system? Junior/mid? What did *you* own versus the team?

## Good vs thin

✓ "Backend team of 5, I was the sole owner of the billing service; stack Java/Spring + PostgreSQL, Kanban with mandatory PR review, deploys via GitLab CI."

✗ "I worked in a development team using modern technologies." — frames nothing; a reader learns nothing about the context the tasks lived in.

## Anti-patterns

- **Drafting prose.** `context.md` is a fact sheet. Lists and fragments are correct here.
- **Marketing copy.** "Leading innovative company" is not a fact. Tegevusala, products, size are.
- **Over-describing a famous employer.** One line; spend the budget on your role.
- **Inventing detail to fill a gap.** If the author doesn't remember the team size, write "team size: unknown — confirm" and move on. Never fabricate.

## Done when

- [ ] Employer(s) and tegevusala captured; every period and environment listed if multiple
- [ ] Team/structure and the author's exact role captured
- [ ] Work environment, tools, and methods named
- [ ] Period dates absolute
- [ ] Prior career path + initial expectations captured
- [ ] `\employer`, `\employerField`, `\team`, `\authorRole` written into `config/config.tex` (or marked `[placeholder]` if truly unknown)
- [ ] Remaining facts recorded in `setup/context.md`, no prose

→ next: [stage-3-tasks.md](stage-3-tasks.md)
