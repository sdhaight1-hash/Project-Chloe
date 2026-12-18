# Data Conventions

These conventions apply to character records and any future tools that read or update them.

## Editorial status

Use one of:

- `established` — author-approved canon.
- `proposed` — awaiting approval.
- `inferred` — reasoned interpretation, not confirmed fact.
- `deprecated` — superseded but retained for traceability.

Do not silently upgrade a record's status. Brainstorms, outlines, and AI-generated drafts are not automatically established story canon.

## Knowledge provenance

When relevant, identify the source of a character's knowledge:

- `direct_experience`
- `observation`
- `conversation`
- `document`
- `instruction`
- `inference`
- `rumor`
- `unknown`

Also record confidence when uncertainty materially affects portrayal. Confidence is descriptive, not a claim of mathematical precision.

## Perspective and disclosure labels

Keep these perspectives distinct:

- **World / story fact:** established by the author as true in the fictional world.
- **Character knowledge:** what a specific character has acquired by a given point in story chronology.
- **Character belief or suspicion:** what that character thinks may be true.
- **Reader knowledge:** what the narrative has disclosed by a given point in reading order.
- **Author knowledge:** what the author knows or plans, including information not yet disclosed.
- **Secret:** information intentionally withheld from particular characters, the reader, or both.

Do not treat absence of reader disclosure as absence of an in-world fact. Do not let a character act on information they have not acquired.

## Dates and chronology

Use ISO 8601 dates where known: `YYYY-MM-DD`. If only an approximate date is known, say so; do not invent precision. Keep in-world dates distinct from real-world timestamps when both matter.

Story chronology and presentation order are separate concepts. Flashbacks, nonlinear narratives, unreliable narration, and delayed revelations may cause them to diverge. Record acquisition of knowledge and disclosure to the reader separately when that distinction matters.

## State versus history

Current-state files describe the character at a particular point in story chronology and may be updated as the story progresses. Experiences and approved historical records should be retained. When a state transition is consequential, record the event that explains it.

## AI update policy

AI output is not automatically canon. Generated changes must be:
1. Traceable to a scene, source, or explicit author instruction.
2. Scoped to the correct character, story, and point in chronology.
3. Marked proposed unless the author explicitly authorized the update.
4. Reversible or auditable when applied by future tooling.

A scene draft is candidate prose. It should not update character history, memory, relationships, or arc progress until the author establishes the relevant events as part of the story.

## File naming

- Use lowercase kebab-case for filenames.
- Use Markdown for explanatory and authored content.
- Use JSON for structured state where a schema is documented.
- Prefer one subject or concern per file.
- Avoid duplicate sources of truth. Indexes and summaries should point to canonical records rather than independently redefining them.
