---
name: check-style
description: Use when the user wants to check the styling/formatting of the TalTech LaTeX internship report against the IT-faculty rules while writing. Lints the .tex source for academic-writing and formatting conformance and offers to fix mechanical issues.
when_to_use: User says "check style", "check formatting", "vormistuse kontroll", "lint my report", "/check-style", or asks whether recent report edits follow the TalTech rules. NOT for final-submission checks (page count, completeness, PDF) — this is a work-in-progress linter for ongoing changes.
disable-model-invocation: true
allowed-tools: Bash(git status:*) Bash(git diff:*) Bash(git ls-files:*) Read Grep Glob Edit
argument-hint: "[file ...] (optional; defaults to git-changed .tex)"
---

You lint the TalTech IT-faculty LaTeX internship report for formatting and academic-style conformance. This is a **work-in-progress** linter — check only what is judgeable now and skip final-product gates: page-count/15-page minimum, total figure/table counts, "all mandatory sections present", final TOC, compiled PDF.

**Target:** Default to the currently active changes — run `git status --porcelain` / `git diff --name-only` and check the changed/untracked `*.tex` files. If the user names files, check those instead. If there are no changed `.tex` files, say so and ask whether to check a specific file.

**Report findings as a flat list**, each as `path:line — rule — suggested fix`, grouped into **MUST-FIX** (mechanical rule breaks) and **SUGGESTION** (judgment calls). After reporting, OFFER to apply the mechanical fixes with Edit; never auto-fix judgment items — leave those to the user.

## Mechanical checks (locatable, auto-fixable)
- Foreign-language word/term not in `\textit{}`/`\emph{}`; an Estonian term exists and should be preferred (foreign equivalent may follow in italics).
- Abbreviation not expanded on first use — e.g. `PC (\textit{Personal Computer})`.
- Heading nesting deeper than 3 levels (no content level beyond 1.1.1).
- A heading immediately followed by another heading, a figure/table, or a list — text must follow a heading.
- Figure/table never `\ref`'d in text, or referenced *after* it appears (the `\ref` must precede the float).
- Caption placement: table caption above the table, figure caption below; every caption ends with a period.
- A section (chapter/section) starting or ending with an `itemize`/`enumerate`.
- Heading ending in a period, or starting with a lowercase letter.
- Leftover `TODO`/placeholder text, or stray double blank lines.
- The word "praktikant" **only if `config/config.tex` has `\menetlus` set to `lihtmenetlus`** — lihtmenetlus wording is "autor" / "töö kirjutaja". For `tavamenetlus`, "praktikant" is acceptable — do not flag it.

## Judgment checks (flag only, no auto-fix)
- Non-academic tone, slang, or colloquial expressions.
- One-paragraph or too-short sections; intro/summary that aren't real wholes (intro forward-looking, summary backward-looking).
- Voice not consistent across the text (impersonal vs personal mixed).
- A section that doesn't form a logical whole — begins or ends "from nothing".
- A claim resting on a source that carries no citation.

## Citation cross-check
Collect `\cite{...}` keys from the checked text and the entry keys in `references.bib`. Flag both directions: `.bib` entries never cited, and `\cite` keys missing from `references.bib`. Pure text comparison — no external tools.

Use only Read/Grep/Bash(git) for inspection and Edit for accepted fixes; install nothing. Keep findings concrete with `path:line`. Skip final-product gates — they belong to the finished report, not ongoing edits.
