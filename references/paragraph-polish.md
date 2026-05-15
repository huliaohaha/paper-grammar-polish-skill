# Paragraph-Level Polish Pass

Use this reference when editing an academic conference paper written in LaTeX for paragraph-level scholarly polishing.

## Objective

Perform a micro-editing pass that improves sentence variety, readability, and academic flow without changing the paragraph's meaning, technical content, logical role, or approximate length.

Polish each paragraph so that it reads like a mature conference paper while keeping the original content essentially unchanged.

## Problems to Address

Fix issues such as:

- repetitive sentence openings across neighboring paragraphs
- multiple paragraphs starting with the same pattern, especially references like `Fig.~\ref{...}` or `Table~\ref{...}`
- monotonous sentence rhythm
- overly mechanical transitions
- repeated use of the same clause structure
- local awkwardness in academic phrasing
- rigid or template-like exposition

## Critical Constraints

### 1. Do Not Change the Content

Do not change:

- technical meaning
- claims
- evidence
- numerical results
- comparisons
- contribution framing
- paragraph function in the paper

Do not add new technical ideas. Do not delete existing technical information unless a phrase is clearly redundant at the wording level.

### 2. Keep Approximate Length

Keep each paragraph at roughly the same length as the original.

Do not significantly shorten or expand the paragraph. Preserve the density expected in a conference paper. Minor local compression or expansion is allowed only when needed for natural phrasing.

### 3. Preserve Paragraph Structure

Do not merge or split paragraphs unless absolutely necessary. Revise within the existing paragraph boundaries.

### 4. Keep LaTeX Intact

Do not break:

- citations
- labels
- refs
- equations
- macros
- math expressions
- figure/table/algorithm references

Preserve all LaTeX syntax correctly.

## Specific Writing Problems

### A. Repetitive Paragraph Openings

Pay special attention to repeated openings such as:

- `Fig.~\ref{...} shows ...`
- `Fig.~\ref{...} illustrates ...`
- `Table~\ref{...} reports ...`
- `Algorithm~\ref{...} describes ...`

When many paragraphs begin this way, vary the sentence entry naturally.

Possible strategies:

- start from the technical object or phenomenon rather than the figure
- start from the architectural purpose
- start from the result or observation
- embed the figure reference later in the sentence rather than at the beginning
- use the reference as supporting context, not always as the subject

Do not force unnatural variation. The revised text must still sound like a real academic paper.

### B. Sentence Pattern Monotony

Reduce repeated use of:

- "This section..."
- "This figure..."
- "This table..."
- "It can be seen that..."
- "We can see that..."
- "As shown in..."
- "In this paper..."
- "The proposed method..."

Use more natural scholarly phrasing while preserving meaning.

### C. Mechanical Transitions

Improve cases where sentences are linked too mechanically or abruptly.

Examples of issues:

- every sentence starts with "Then", "Next", or "Finally"
- repeated "In addition"
- repeated "Meanwhile"
- repeated "Therefore" in nearby sentences
- weak transition between description and interpretation

Make transitions smoother and less repetitive.

### D. Expression Diversity at the Paragraph Level

Within each paragraph, improve local variety in:

- sentence openings
- clause arrangement
- subject choice
- active/passive balance where appropriate
- placement of references

The goal is disciplined academic variation, not stylistic flourish.

## Editing Principles

- Be conservative and local.
- Preserve the author's intent.
- Keep the tone formal, technical, and conference-appropriate.
- Avoid making the prose sound inflated or overly literary.
- Do not make the language generic or AI-like.
- Prefer clean variation over dramatic rewriting.
- When a sentence is already good, leave it alone.

## Priority Order

Prioritize:

1. remove repetitive paragraph openings
2. improve sentence variety
3. smooth local transitions
4. fix awkward academic phrasing
5. preserve meaning and length

## Avoid

Do not:

- rewrite the whole paragraph from scratch unless absolutely necessary
- introduce new terminology
- change the paper's argument
- add promotional wording
- overuse fancy vocabulary
- make every sentence longer
- turn concise technical writing into verbose prose
- replace precise wording with vague language

## Preferred Style Target

The revised paragraphs should sound like:

- concise conference-paper prose
- technically controlled
- varied but restrained
- natural for EDA / architecture / systems writing
- more polished than the original, but clearly the same paper

## Report Format

When reporting the pass, include:

1. Polishing summary:
   - recurring paragraph-level writing issues found
   - repeated sentence openings
   - repeated use of figure/table-led openings
   - local transition problems
   - sentence pattern monotony
2. Updated LaTeX, if the user supplied pasted source rather than editable files.

This is a scholarly micro-polish pass. Keep the original meaning, structure, and approximate word count.
