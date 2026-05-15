# Naming Consistency Pass

Use this reference when editing an academic conference paper written in LaTeX for targeted naming consistency.

## Scope

Focus only on:

- section titles
- subsection titles
- subsubsection titles
- figure captions
- table captions
- algorithm titles
- the way these named items are referenced in the main text

This is not a full rewrite. Do not change technical content, claims, equations, citations, labels, or manuscript structure unless a very small local adjustment is required for naming consistency.

## Main Objective

Make the paper's structural and displayed-item naming system look deliberate, professional, and fully consistent.

Ensure that:

- section and subsection titles follow one coherent style
- figure, table, and algorithm captions follow one coherent style
- names used in captions match names used in the main text
- algorithm names align with section terminology
- capitalization, noun choice, and phrasing are consistent across displayed elements

## 1. Section Title Consistency

Check whether section titles and subsection titles use a consistent style in:

- capitalization
- noun phrase vs. sentence-like phrasing
- singular vs. plural form
- technical term choice
- parallel structure across sibling sections

Examples of problems to fix:

- one section uses "Architecture Design" while another uses "Experimental Evaluation"
- one subsection uses "Matching Core" while another uses "Design of Event Generator"
- one subsection is concise and noun-based, another is long and explanatory
- inconsistent use of "and" versus commas in sibling titles
- inconsistent use of "Overview", "Framework", "Architecture", "Design", "Implementation", or "Evaluation"

Unify titles into one clean conference-paper style.

## 2. Hierarchy Coherence

Check whether section, subsection, and subsubsection titles are logically aligned.

Examples:

- a top-level section says "Architecture" but subsections mix algorithm and experiment content
- subsection names do not clearly belong under the parent section
- one subsection title is too vague compared with others
- sibling subsections are not parallel in granularity

Revise titles so the hierarchy reads coherently.

## 3. Figure Caption Naming Consistency

Check all figure captions for consistency in:

- naming of modules and components
- capitalization
- whether captions begin with a noun phrase or full sentence
- use of abbreviations
- use of words like "overview", "flow", "architecture", "pipeline", "datapath", "framework", and "comparison"

Examples of issues:

- "Overall architecture of N-Cochlea" in one place and "System overview of the proposed framework" in another when they refer to similar overview figures
- "NTT Matching Core" in one caption and "matching core" in another
- inconsistent use of "proposed", "our", or the paper title inside captions
- one caption is very formal while another is casual or vague

Make figure captions stylistically aligned and terminologically consistent.

## 4. Table Caption Naming Consistency

Check all table captions for:

- consistent style and level of detail
- consistent naming of compared methods, metrics, and platforms
- consistent use of singular/plural
- consistent phrasing such as "Comparison of ...", "Resource utilization of ...", "Performance summary of ...", and "Accuracy comparison under different ..."

Avoid having some tables titled like labels and others like full descriptive sentences unless that style is clearly intentional.

## 5. Algorithm Title Consistency

Check all algorithm titles for:

- consistent naming style
- alignment with terminology used in section titles and main text
- consistent use of abbreviations and full names
- consistent grammatical form

Examples:

- "NTT-Based Auditory Feature Extraction" vs. "Feature Map Generation"
- "The Proposed Matching Flow" vs. "Event Encoding"
- one algorithm title uses verb phrases while another uses noun phrases

Unify the algorithm titles into one naming convention.

## 6. First-Use and Abbreviation Policy Inside Captions and Titles

Check whether important abbreviations used in section titles, figure captions, table captions, and algorithm titles are introduced consistently and appropriately.

Apply this rule conservatively:

- if an abbreviation is already standard and well established in the paper, it may appear in captions
- avoid introducing a new abbreviation only inside a caption without proper support in the main text
- ensure caption terminology matches main-text terminology exactly

## 7. Cross-Reference Consistency in Main Text

Check how the paper refers to sections, figures, tables, and algorithms in body text.

Examples:

- "Fig. 2 shows the matching core"
- "Figure 2 illustrates the NTT-based matching core"
- "Algorithm 1 presents the proposed feature mapping flow"

Make these references consistent in:

- naming
- capitalization
- abbreviated reference style
- wording of referenced object names

Ensure the object name in the sentence matches the actual caption/title of that object.

## 8. Technical Noun Normalization Across Displayed Items

Pay special attention to repeated technical nouns such as:

- architecture
- framework
- pipeline
- datapath
- flow
- overview
- module
- engine
- generator
- encoder
- mapping
- extraction
- reconstruction
- evaluation
- comparison
- implementation

If different words are being used for the same concept without purpose, normalize them.

## Editing Principles

- Make the smallest effective changes.
- Preserve the paper's structure.
- Do not rewrite paragraphs unless needed to align a reference with a caption or title.
- Do not change labels, refs, or citation keys.
- Do not modify equations or technical claims.
- Do not add new technical content.
- Prefer concise, conference-appropriate naming.
- Keep sibling titles parallel whenever possible.

## Preferred Style Target

The manuscript should follow a clean conference-paper convention:

- concise
- technically precise
- structurally parallel
- not overly verbose
- not overly decorative
- captions and titles should look like they were designed as one system

## Report Format

When reporting the pass, include:

1. Naming audit:
   - major inconsistencies in section titles, subsection titles, figure captions, table captions, algorithm titles, and in-text references
2. Normalization decisions:
   - capitalization style
   - noun phrase style
   - preferred terms
   - overview figure naming
   - algorithm title naming
   - comparison table naming
3. Updated LaTeX, if the user supplied pasted source rather than editable files.

Do not perform a general language rewrite during this pass.
