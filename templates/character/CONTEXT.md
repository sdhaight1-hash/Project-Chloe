# Character Context Index

This file is the navigation layer for this character workspace. Read it after `CLAUDE.md`. Do not load every linked record by default.

## Read first

- `DOSSIER.md` — concise overview and links to canonical character records.
- `AGENTS.md` — reusable characterization, writing, and update procedures.
- `state/current-state.json` — present circumstances, when relevant to the task.

## Record areas

| Area | Purpose |
|---|---|
| `identity/` | Background, physical appearance, physical history, temperament, voice |
| `psychology/` | Motivations, values, fears, beliefs, embodied impulses, internal conflicts |
| `knowledge/` | Education, skills, interests, expertise, worldview |
| `relationships/` | This character's perspective on other people |
| `history/` | Biography, formative events, chronology |
| `experiences/` | Records of consequential events |
| `memory/` | Memory index and consolidated recollections |
| `behavior/` | Physicality, expressive movement, habits, social patterns, recurring tactics, dialogue |
| `state/` | Mutable present-tense state |
| `artifacts/` | Portraits and reference materials |

Directories are created as needed. An empty directory is not a requirement and missing records should not be treated as negative facts.

## Develop this character through contextual inquiry

Read `AGENTS.md`, the current dossier, and only relevant domain records. Use the [Character Development Session Protocol](../../docs/CHARACTER_DEVELOPMENT_SESSION_PROTOCOL.md) as the practical session procedure, supported by the [Dynamic Contextual Questioning Framework](../../docs/DYNAMIC_CONTEXTUAL_QUESTIONING_FRAMEWORK.md) and [Question Design Guidelines](../../docs/QUESTION_DESIGN_GUIDELINES.md). Consult `development/INQUIRY.md` when present. Treat inquiry records as working navigation and history, not canonical character facts.

Chloe should orient to the author's objective, identify the most useful opportunity, and dynamically choose whether to ask, propose, analyze, compare, summarize, defer, or move on. Let the author's responses and unexpected discoveries shape the session. Do not follow a fixed questionnaire or force completion.

## Retrieval routes

### Develop physical characterization
Read `identity/appearance.md` and the [Physical Characterization Model](../../docs/PHYSICAL_CHARACTERIZATION_MODEL.md). When developing how the character moves and behaves physically, read `behavior/physicality.md` when present and follow the [Physicality Model](../../docs/PHYSICALITY_MODEL.md). When the author supplies a visual reference for physical analysis, also follow the [Physical Reference Image Analysis Protocol](../../docs/PHYSICAL_REFERENCE_IMAGE_ANALYSIS_PROTOCOL.md). Treat image analysis as Layer 4 working material until reviewed; keep visual estimates distinct from measured or author-established facts. Retrieve relevant physical history, character statements, accepted experiences, and social interactions as needed. Give additional descriptive attention to aspects whose personal, social, narrative, or distinctive significance warrants it; do not assume every feature or behavior needs equal depth.

### Write a scene
Start from the story's scene brief and narrative perspective. Retrieve this character's dossier, current state, relevant psychology and embodied impulses, expressive behavior, knowledge, relationships with scene participants, and only the memories or experiences that bear on the scene. The scene brief owns immediate circumstances, objectives, obstacles, tactics, subtext, status dynamics, and moment-before.

### Review characterization
Read the relevant accepted scenes and compare the portrayal with this character's established psychology, knowledge, behavior, and relationship records. Distinguish baseline tendencies from scene-specific choices. Do not treat one draft as evidence of permanent characterization. Reassess descriptive priorities when new information changes what matters to the character or story.

### Update after an accepted event
Use the accepted story scene/event as evidence. Create or update only the affected character-specific experience, memory, knowledge, relationship, state, or development records. A single scene may support a new observation without proving a permanent pattern. Keep each record perspective-specific and link it back to the source event.

## Canonical ownership

This workspace owns this character's identity, psychology, knowledge, personal experiences, memories, relationship perspectives, recurring behavior, and current state. Story membership, accepted scene prose, shared world canon, scene briefs, and story chronology belong in their respective story or world workspaces.

Indexes and the dossier are navigational summaries. They must link to canonical records rather than establish duplicate sources of truth.

## Project conventions

See [data conventions](../../docs/DATA_CONVENTIONS.md), the [character portrayal model](../../docs/CHARACTER_SYSTEM.md#3-character-portrayal-model), the [physical characterization model](../../docs/PHYSICAL_CHARACTERIZATION_MODEL.md), the [physicality model](../../docs/PHYSICALITY_MODEL.md), and the [ICM workspace model](../../docs/ICM_WORKSPACE_MODEL.md) for status, provenance, chronology, context layers, and update rules.
