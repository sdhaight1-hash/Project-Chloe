# Data Conventions

These conventions apply to character records and any future tools that read or update them.

## Editorial status

Use one of:

- `established` — author-approved canon.
- `proposed` — awaiting approval.
- `inferred` — reasoned interpretation, not confirmed fact.
- `deprecated` — superseded but retained for traceability.

Do not silently upgrade a record's status.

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

## Perspective labels

Use explicit language to distinguish:
- Objective or author-established fact.
- What the character believes.
- What the character suspects.
- What the character has been told.
- What the character does not know.
- What the author knows but the character must not know.

## Dates and chronology

Use ISO 8601 dates where known: `YYYY-MM-DD`. If only an approximate date is known, say so; do not invent precision. Keep in-world dates distinct from real-world timestamps when both matter.

## State versus history

Current-state files describe the present snapshot and may be overwritten as the character changes. Experiences and approved historical records should be retained. When a state transition is consequential, record the event that explains it.

## AI update policy

AI output is not automatically canon. Generated changes must be:
1. Traceable to a scene, source, or explicit author instruction.
2. Scoped to the correct character and world.
3. Marked proposed unless the author explicitly authorized the update.
4. Reversible or auditable when applied by future tooling.

## File naming

- Use lowercase kebab-case for filenames.
- Use Markdown for explanatory and authored content.
- Use JSON for structured state where a schema is documented.
- Prefer one subject or concern per file.
- Avoid duplicate sources of truth. Indexes and summaries should point to canonical records rather than independently redefining them.