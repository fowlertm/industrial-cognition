---
type: protocol
title: "Question Protocol — Paper & Lecture Notes"
created: 2026-10-20
---

# Question Protocol

How study questions are written for papers (and lectures) in the Industrial Cognition project. The `/paper-questions` skill follows this file; edit it here to change how questions are written.

## Inputs

Read these before writing any questions:

| File | Role |
|------|------|
| `current_perspective/priorities.md` | Which areas matter most — weights the choice of areas |
| `current_perspective/my_framework.md` | Trent's current positions — research questions should test them, not just illustrate them |
| `current_perspective/list_of_thematic_questions.md` | The open questions, with stable IDs — every research question targets one |
| `research/background/artificial-intelligence/ai-philosophy/_context.md` | Background on the four concepts (intelligence, agency, consciousness, vitality) and the unbundling question |
| `research/background/*/_context.md` (any others, e.g. `philosophy-of-mind/`) | Trent's commitments, tensions and reading background per area. Read the ones for areas the paper touches |

## Note shape

One folder per paper: `research/papers_books_notes/<paper-slug>/<paper-slug>.md`, with the PDF beside it if there is one.

```yaml
---
type: paper-note
title: "Full paper title"
authors: [Last, First; ...]
year: 2025
source: https://arxiv.org/abs/...   # or DOI / URL
pdf: paper-slug.pdf                  # omit if none
areas: [EPI, MIND]
thematic_questions: [EPI-01, MIND-01]
tags: [q/EPI-01, q/MIND-01]
date_added: 2026-10-20
status: unread                       # unread | reading | done
---
```

Sections, in order:

1. `# <Title>` and a one-line metadata line (authors, year, link)
2. `## Summary` — the argument in 1–3 paragraphs, then 4–8 bullets of key claims
3. `## Questions`
   - `### General` — questions 1–10
   - `### Research` — questions 11–20, numbering continued
4. `## Notes` — left empty for Trent

Lecture transcripts use the same `## Questions` structure; their existing frontmatter stays as it is, with `areas`, `thematic_questions` and `tags` added.

## General questions (~8–10)

Understanding the source on its own terms: what the main claims are, how key terms are defined, how the argument or method works, what the evidence is, and how the parts connect. Ask about terms in italics and technical claims. Each one should be answerable from the source alone.

## Research questions (~8–10)

Each research question:

- **Targets one thematic question**, shown as a prefix: `11. **[MIND-01]** ...`. Use the most specific ID that fits.
- **Comes from the paper.** It quotes or names a specific claim, result or move, then asks what it means for the thematic question.

Choosing what to ask:

- Pick the **2–4 areas the paper actually touches**, weighted by `priorities.md`. Don't spread across every area.
- **Include epistemology wherever there's a real hook**, since it ranks first. A real hook means the paper makes assumptions about concepts, definitions, induction or how its claims are validated. Don't force it.
- **Push on the framework.** When a paper bears on a position in `my_framework.md`, at least one question should test that position: where the paper challenges it, or what it would take to defend it.
- **Flag conflations.** When a paper moves between intelligence, agency, consciousness and life without saying so, ask about it directly.
- Mix question types: interpretation, critique, connections to other areas, and what evidence would settle the question.

## Thematic questions and how they sharpen

Thematic questions start vague and get sharper as reading goes on. For example, "How is the mind related to the brain?" might later become "What are the different emergentist accounts of consciousness?" The format lets that happen while old notes still point to the right place.

Each thematic question looks like this:

```markdown
### MIND-01 — How is the mind related to the brain?
- **Status:** open            <!-- open | split | retired -->
- **History:**
  - 2026-10-20 — seeded from priorities.md
```

Three ways a question changes:

1. **Refine:** same question, sharper wording. Change the heading text and keep the ID. Add a History line with the old wording and the paper that prompted the change. Old notes still point to the right question.
2. **Split:** the question breaks into separate questions. Add children with dotted IDs (`MIND-01.1`, `MIND-01.2`) as their own `###` entries under the parent. Set the parent to `split` and list its children. The parent stays as the umbrella, and old notes tagged with it still make sense.
3. **Retire:** answered, merged, or no longer interesting. Set the status to `retired`, add a History line saying why, and point to where it went if anywhere. **Never delete or reuse an ID.**

**Only Trent changes thematic questions.** After each paper, the skill suggests changes in the `## Proposed changes` section at the bottom of the thematic questions file. Each entry says which ID, which kind of change (refine / split / new / retire), the proposed wording, and which paper prompted it, with a link. Trent accepts by applying the change and deleting the entry, or rejects by deleting it. Suggest changes only when a paper actually prompted one; most papers won't.

New areas and new questions are welcome, proposed the same way. Area codes so far: `EPI`, `MIND`, `CON`, `FOUND`, `ALIGN`, `NEURO`, `ARCH`.

## Finding papers by question

Each note puts its IDs in frontmatter `tags` as `q/<ID>`, written with `/` for children: `MIND-01.1` → `q/MIND-01/1`. In Obsidian:

- The **Tags pane** shows a count under `q/`. That's the quickest way to see which questions are crowded and which are neglected.
- **Searching** `tag:#q/MIND-01` finds notes tagged with the question or any of its children.
