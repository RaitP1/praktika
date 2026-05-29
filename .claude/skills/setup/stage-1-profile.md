# Stage 1 — Profile & eligibility

Capture who the author is and prove they may sit the praktikaaine under lihtmenetlus, then write the durable facts into `config/config.tex` and `setup/profile.md`. This is the first stage to edit `config.tex` (Stage 2 adds the employer/team scalars). **Never advance until every eeldusaine is confirmed passed and ≥1 yr erialane experience is confirmed.**

## Ask the author, in order

1. **Course** — which curriculum: **IAAB** (IT süsteemide administreerimine) or **IADB** (IT süsteemide arendus)? Everything else branches on this.
2. **Identity** — full name (eesnimi + perekonnanimi) and student code (üliõpilaskood).
3. **Õppekava version** — which version are they on (e.g. IADB has `17/22` and later)? Matters because eeldusained lists differ by version.
4. **Report language** — Estonian (default for IAAB/IADB) or English? English on an Estonian curriculum needs prior curator approval *and* an Estonian kokkuvõte — flag this, don't silently allow it.
5. **Experience** — confirm ≥1 year cumulative erialane (IT-field) work experience. Get rough employer + period spans; this seeds Stage 2.

## Resolve eeldusained

Read the chosen curriculum's list: `docs/eeldusained/<course>/eeldusained-<course>.md`. Subject detail files live either in that course folder or directly in `docs/eeldusained/` (shared — ITI0102, ICA0005, ICA0013, ICA0019).

**Alternatives matter.** Where a row offers choices separated by `/` or *või*, the author needed only **one** of them — ask which they took, never require all.

| Course | Rows with alternatives — ask which ONE they took |
|--------|--------------------------------------------------|
| IAAB | ICA0013 / ICA0019 (Arvutivõrkude alused) · ICA0011 / ICA0021 (Skriptimiskeeled) |
| IADB | IEE1100 / ICA0013 / ICA0019 (Arvutivõrgud *või* Arvutivõrkude alused) · ICD0011 / ICD0024 (Veebirakendused Java *või* C# baasil) |

For each subject (fixed or chosen): confirm the author **passed** it. If any is unpassed, the author is not eligible — stop and say so plainly; do not write a partial set.

### When the answer is vague

- "I think I passed networking" → ask for the exact course code and the semester; eligibility is binary, not a guess.
- "I did one of the scripting ones" → make them name ICA0011 *or* ICA0021; the resolved set records the specific code taken.

## Write the resolved facts into config.tex

The commands already exist in `config/config.tex` as marked `[placeholder]`s in the editable block **above** the `DO NOT EDIT BELOW THIS LINE` marker — **fill them, do not add new ones.** Replace the placeholder values for `\authorName`, `\studentcode`, `\lang` (`EST` or `ENG`), the report title (`\thesisTitleEst` and `\thesisTitleEng`), and `\eeldusained` — strip the `[...]` brackets. Collapse eeldusained alternatives to the one actually taken:

```latex
\newcommand{\eeldusained}{ICA0001 Operatsioonisüsteemid ja nende haldamine, ITI0102 Programmeerimise algkursus, ...}
```

This is **not optional** and **not only** in `profile.md` — the report's eligibility statement and title page read from `config.tex`.

## `setup/profile.md` should record

Course, name, student code, õppekava version, report language, the resolved eeldusained set (code + name, with which alternative was chosen noted), and a one-line experience summary (employers + spans). Facts only.

## Done when

- [ ] Course (IAAB/IADB), name, student code, õppekava version, language captured
- [ ] Every eeldusaine for that course confirmed passed; alternatives resolved to the one taken
- [ ] Resolved set written into `config/config.tex` as `\eeldusained` (placeholders stripped)
- [ ] ≥1 yr cumulative erialane experience confirmed
- [ ] `setup/profile.md` written, facts only

→ next: [stage-2-context.md](stage-2-context.md)
