# Global Consistency Pass

Use this reference for a fine-grained editorial cleanup of an academic conference paper written in LaTeX. This is not a full rewrite.

## Objective

Check the entire paper for terminology consistency, abbreviation first-use correctness, notation consistency, caption/reference alignment, grammar, and local submission polish.

## 1. Terminology Consistency

Check the entire paper for inconsistent naming of the same concept, module, dataset, metric, architecture component, baseline, or method.

Examples of what to fix:

- the same module written in multiple ways
- singular/plural inconsistency for technical blocks
- capitalization inconsistency
- abbreviation inconsistency
- variants such as "matching core" vs. "Matching Core" vs. "NTT matching core"
- variants such as "twiddle factor generator" vs. "Twiddle Factors Generator" vs. "TF generator"
- variants such as "event generator" vs. "Event Generation module"
- variants such as "feature map" vs. "auditory feature map" when they refer to the same object
- variants such as "transform domain" vs. "transform-domain" if the manuscript should use one style consistently
- variants such as dataset names, benchmark names, platform names, and model names

Unify these expressions across the full paper.

## 2. First-Mention Rule for Abbreviations

For every important technical term, ensure:

- the first appearance in the main text uses the full name followed by the abbreviation in parentheses
- all later appearances use the abbreviation consistently

Examples:

- Number Theoretic Transform (NTT)
- Inverse Number Theoretic Transform (INTT)
- Twiddle Factors Generator (TFG)
- Field Programmable Gate Array (FPGA)
- Signal to Noise Ratio (SNR)

Apply this rule carefully and globally. Do not repeatedly redefine abbreviations after the first proper introduction unless required at the start of a new major section and clearly beneficial.

## 3. Proper Noun and Technical Style Normalization

Check and normalize:

- dataset names
- platform names
- chip / FPGA board names
- conference names
- paper names when mentioned in prose
- baseline method names
- module names defined by this paper

Use a consistent academic style throughout.

## 4. Internal Notation Consistency

Check consistency between:

- text and equations
- text and algorithm blocks
- text and figure captions
- text and tables
- section text and experimental setup

Examples:

- if a symbol is introduced as `F`, do not later call the same object `M` without reason
- if a module is called `TFG` in the architecture section, do not call it `TFU` elsewhere
- if a figure caption uses one name and the main text uses another, unify them
- if a variable or acronym appears in tables, make sure it matches the main text

## 5. Hyphenation and Formatting Consistency

Make the manuscript consistent in style for compound technical phrases.

Examples:

- transform domain / transform-domain
- hardware oriented / hardware-oriented
- low power / low-power
- event driven / event-driven
- on chip / on-chip
- fixed point / fixed-point
- real time / real-time when used adjectivally

Choose a style that fits academic hardware papers and apply it consistently.

## 6. Capitalization Consistency

Normalize capitalization for:

- section-internal named modules
- figure component labels referenced in text
- baseline names
- common technical nouns that should not be unnecessarily capitalized

If the paper defines a module as a formal block, keep that naming style consistent.

## 7. Grammar and Micro-Level Paper Polish

Fix only local issues such as:

- article misuse
- singular/plural mismatch
- subject-verb agreement
- awkward phrasing
- repeated words
- punctuation around equations, figures, tables, and citations
- overly long sentences that can be split locally
- missing commas that affect clarity
- inconsistent tense in neighboring sentences when describing the same completed experiment or the same architectural fact

Keep the tone academic, concise, and natural.

## 8. Caption and Cross-Reference Consistency

Check all figure and table captions for:

- naming consistency with the main text
- abbreviation policy consistency
- grammar and punctuation
- alignment with what the figure or table actually shows

Also check textual references such as:

- Fig. 1
- Table II
- Algorithm 1
- Section III

Use one consistent reference style already present in the paper unless there is obvious inconsistency.

## 9. Preserve LaTeX Integrity

Do not break:

- labels and refs
- citations
- equations
- algorithm environments
- figure/table environments
- macros
- formatting commands
- bibliography keys

Do not invent references. Do not modify citation keys. Do not change math unless required for obvious notation consistency. Do not alter technical claims or numerical results.

## Editing Principles

- Be conservative.
- Prefer precise local edits over global rewriting.
- Preserve author intent.
- Do not reinterpret the contribution.
- Do not make the prose sound generic or AI-like.
- Keep it natural and conference-appropriate.
- Do not add new technical content unless needed to fix an abbreviation introduction or a local clarity issue.
- Do not delete content simply because it is dense.
- Only remove exact or near-exact redundancy.

## Special Priorities

- Prioritize term consistency over stylistic creativity.
- Prioritize first-use full name plus abbreviation correctness.
- Prioritize consistency of module names, dataset names, platform names, and evaluation metrics.
- Keep the paper's existing structure unchanged unless a tiny local adjustment is necessary.
- Do not convert the paper into a different writing style.
- Keep the wording compact enough for a conference paper.

## Report Format

When reporting the pass, include:

1. Revision summary:
   - terminology inconsistencies found and how they were unified
   - abbreviations whose first introduction was fixed
   - notation inconsistencies corrected
   - repeated or conflicting names for the same module or concept
   - figure/table caption consistency fixes
   - uncertain places handled conservatively
2. Updated LaTeX, if the user supplied pasted source rather than editable files.
