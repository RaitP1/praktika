# Eeldusained — course detail files

This folder holds one markdown file per course, copied from its **ainekava**
(course syllabus) in ÕIS. These files are the evidence base for two parts of the
report:

- **Stage 1 (eligibility)** — confirming the prerequisite courses (*eeldusained*)
  for your curriculum were passed. The required sets are listed in
  [`iaab/eeldusained-iaab.md`](iaab/eeldusained-iaab.md) and
  [`iadb/eeldusained-iadb.md`](iadb/eeldusained-iadb.md).
- **Stage 4 (studies analysis)** — naming the specific courses that helped during
  your practice, with concrete examples tied to your tasks.

The committee wants **named courses with concrete examples**, so having the
ainekava on hand lets you quote a course's actual aims or learning outcomes
instead of paraphrasing from memory.

## You can add any course — not just the prerequisites

The files already here cover the *eeldusained* for IAAB and IADB. But the
studies analysis may reference **any** course that proved useful — including
electives or courses outside the prerequisite list. If a course helped and isn't
already here, add it yourself.

## How to add a course

1. Open the course in **ÕIS** and find its **ainekava** (course syllabus).
2. Copy the relevant fields: course code, title, aims, brief
   description, and learning outcomes.
3. Save it as `<coursecode>.md` (lowercase code, e.g. `ica0005.md`) in this
   folder. Courses shared across curricula go at the top level; a
   curriculum-specific course can go in `iaab/` or `iadb/`.
4. Match the structure of an existing file — see [`ica0005.md`](ica0005.md) for
   the layout (header table → *Course aims* → *Learning outcomes* → optional
   *Study literature*).

## Referencing a course in the report

In the analysis chapter (`chapters/kogemuse_analuus.tex`), name the course by
code and title and tie it to a concrete task — e.g. *"ICA0005 (Andmebaasisüsteemide
alused) õpetatud normaliseerimine oli aluseks andmemudeli valikule ülesandes X."*
If you quote the ainekava text directly, cite ÕIS as a source in `references.bib`
the same way as any other source (see `docs/checklist.md`, §5 Viitamine).
