---
name: paper-polishing
description: Use when polishing academic LaTeX manuscripts, especially conference papers, for conservative editing tasks such as terminology consistency, abbreviation first-use rules, notation consistency, section/title/caption/algorithm naming alignment, and paragraph-level scholarly micro-polishing while preserving technical claims and LaTeX syntax.
---

# Paper Polishing

Use this skill when the user asks to polish, revise, clean up, or check consistency in an academic LaTeX manuscript.

## Core Rules

- Preserve the paper's technical meaning, contribution, claims, numerical results, citations, labels, refs, equations, algorithms, figures, tables, macros, and bibliography keys.
- Make conservative, local edits. Do not rewrite the manuscript unless the user explicitly asks for a rewrite.
- Keep the tone concise, natural, academic, and conference-appropriate.
- Prioritize consistency and submission quality over stylistic creativity.
- If working with files, edit the LaTeX source directly and summarize the changes. If the user provides pasted LaTeX, return the revised LaTeX in the requested format.

## Choose the Pass

Select the smallest relevant pass for the user's request:

- For full-paper terminology, abbreviation, notation, caption, and consistency cleanup, read `references/global-consistency.md`.
- For section titles, subsection titles, captions, algorithm titles, and in-text reference naming consistency, read `references/naming-consistency.md`.
- For paragraph-level scholarly micro-polishing, sentence rhythm, repeated openings, and local academic flow, read `references/paragraph-polish.md`.

If the user asks for a complete polish, apply the passes in this order:

1. Global terminology and abbreviation consistency.
2. Naming consistency for titles, captions, algorithms, and references.
3. Paragraph-level micro-polish.

## Output Guidance

When editing files directly, provide:

- a concise revision summary
- key terminology or naming decisions
- any uncertain choices handled conservatively
- tests or checks performed, if applicable

When returning revised LaTeX in chat, preserve the original structure and include only the output format requested by the selected pass.
