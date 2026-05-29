# Stage 1 — Profile & procedure

Capture who the author is and **which menetlus they are doing** — that choice forks the rest of the report — then write the durable facts into `config/config.tex` and `setup/profile.md`. This is the first stage to edit `config.tex` (Stage 2 adds the employer/team/supervisor scalars).

**Eligibility is not checked.** Assume the author is eligible. Do not gate on eeldusained or work-experience length; just record the profile and move on.

## Ask the author, in order

1. **Menetlus** — are they doing **lihtmenetlus** or **tavamenetlus**? This is the first and most consequential question; everything downstream branches on it. If the author is unsure, explain the difference:
   - **lihtmenetlus** — no company supervisor; the report frames the author's *whole prior erialane experience*, and the author is referred to as "autor" / "töö kirjutaja".
   - **tavamenetlus** — a supervised placement during studies; a company supervisor is named on the title page and the analysis assesses collaboration with them; the word "praktikant" is fine.
2. **Course** — which curriculum: **IAAB** (IT süsteemide administreerimine) or **IADB** (IT süsteemide arendus)? This is recorded for context and later informs which `docs/eeldusained/<course>/` catalog Stage 4 draws on.
3. **Identity** — full name (eesnimi + perekonnanimi) and student code (üliõpilaskood).
4. **Report language** — Estonian (default for IAAB/IADB) or English? English on an Estonian curriculum needs prior curator approval *and* an Estonian kokkuvõte — flag this, don't silently allow it.

## Write the resolved facts into config.tex

The commands already exist in `config/config.tex` as marked `[placeholder]`s in the editable block **above** the `DO NOT EDIT BELOW THIS LINE` marker — **fill them, do not add new ones.** Replace the placeholder values for:

- `\menetlus` — `lihtmenetlus` or `tavamenetlus` (lowercase, no brackets). This drives the title-page supervisor line and the report's terminology, so it must be set correctly here.
- `\authorName`, `\studentcode`
- `\lang` — `EST` or `ENG`
- the report title (`\thesisTitleEst` and `\thesisTitleEng`)

Strip the `[...]` brackets. Setting `\menetlus` is **not optional** — the scaffold and every later stage read it.

## `setup/profile.md` should record

Menetlus, course, name, student code, report language, and a one-line summary of prior erialane experience (employers + rough spans) to seed Stage 2. Facts only.

## Done when

- [ ] Menetlus chosen and written into `config/config.tex` as `\menetlus` (placeholder stripped)
- [ ] Course (IAAB/IADB), name, student code, language captured
- [ ] `\authorName`, `\studentcode`, `\lang`, title written into `config/config.tex` (placeholders stripped)
- [ ] `setup/profile.md` written, facts only

→ next: [stage-2-context.md](stage-2-context.md)
