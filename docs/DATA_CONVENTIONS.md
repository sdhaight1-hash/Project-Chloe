# Data Conventions

These conventions apply to character, story, series, and future tool records.

## Editorial status

Use one of:

- `established` — author-approved canon.
- `proposed` — awaiting approval.
- `inferred` — reasoned interpretation, not confirmed fact.
- `deprecated` — superseded but retained for traceability.

Do not silently upgrade a record's status. Workflow states such as draft, under review, accepted, and superseded describe an artifact's lifecycle; they are not substitutes for editorial status.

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

## Characterization evidence

When recording a psychological interpretation, behavioral tendency, expressive pattern, or development claim, distinguish:

- **Observation:** what the character demonstrably did, said, or experienced.
- **Interpretation:** what the author or analyst thinks the behavior may mean.
- **Pattern:** a recurring tendency supported by more than one relevant observation, where possible.
- **Counterexample:** a meaningful instance that complicates or contradicts the pattern.
- **Condition:** the context in which the pattern tends to appear or disappear.

Link interpretations and patterns to accepted scenes, experience records, or explicit author decisions. Do not turn a single scene into a permanent trait without authorial intent. Mark uncertain interpretations as inferred or proposed.

## Perspective labels

Use explicit language to distinguish:
- Objective or author-established fact.
- What the character believes.
- What the character suspects.
- What the character has been told.
- What the character does not know.
- What the narrator can disclose.
- What the viewpoint character can perceive or know.
- What the author knows but the narrator or character must not reveal.

## Dates and chronology

Use ISO 8601 dates where known: `YYYY-MM-DD`. If only an approximate date is known, say so; do not invent precision. Keep in-world dates distinct from real-world timestamps when both matter.

Distinguish:
- **Story time:** when an event occurs in the fictional chronology.
- **Presentation order:** where the scene appears in the manuscript.
- **Record time:** when a file or record was created or revised.

These orders may differ, especially with flashbacks, parallel timelines, and non-linear narratives.

## Stable identifiers and references

Give durable entities stable IDs: series, story, character, scene, event, arc, and perspective records. Filenames may change; IDs should not. Cross-reference canonical records by ID and link.

An index may contain labels and concise navigation metadata, but the authoritative content belongs in one source record. Do not duplicate full biographies, accepted scenes, event accounts, or arc histories in indexes.

## State versus history

Current-state files describe the present snapshot and may be overwritten as the character changes. Experiences and approved historical records should be retained. When a state transition is consequential, record the event that explains it.

## ICM workspace conventions

Use the context layers defined in [ICM_WORKSPACE_MODEL.md](ICM_WORKSPACE_MODEL.md):

- Layer 0: `CLAUDE.md` — workspace identity and invariant rules.
- Layer 1: `CONTEXT.md` — navigation and retrieval map.
- Layer 2: `AGENTS.md` or focused task instructions — procedures.
- Layer 3: persistent canonical records.
- Layer 4: drafts, proposals, review reports, and temporary working artifacts.

Do not force every workspace to contain every layer or directory. Create records when they have real content. Missing files mean "not recorded", not "does not exist".

## AI update policy

AI output is not canon. Generated changes must be:
1. Traceable to an accepted scene, source, or explicit author instruction.
2. Scoped to the correct character, story, series, and continuity branch.
3. Marked proposed unless the author explicitly authorized the update.
4. Reversible or auditable when applied by future tooling.

Separate drafting, review, author acceptance, and continuity updates. Do not mutate canonical character or story records during ordinary prose generation.

## File naming

- Use lowercase kebab-case for filenames.
- Use Markdown for explanatory and authored records.
- Use JSON for structured state where a schema is documented.
- Prefer one subject or concern per file.
- Avoid duplicate sources of truth. Indexes and summaries should point to canonical records rather than independently redefining them.
