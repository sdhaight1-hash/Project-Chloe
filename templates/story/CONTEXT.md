# Story Context Map

This is the navigation layer for one story. Read it after `CLAUDE.md`. Do not load every linked record by default.

## Workspace map

| Path | Layer | Responsibility |
|---|---:|---|
| `STORY.md` | 3 | Canonical story identity, premise, scope, and story-level rules |
| `AGENTS.md` | 2 | Invariant workspace rules and task routing |
| `instructions/` | 2 | Single-purpose procedures for drafting, review, acceptance, and character updates |
| `cast/README.md` | 3 | Story membership and links to character workspaces |
| `canon/README.md` | 3 | Story-specific established facts and source links |
| `chronology/README.md` | 3 | Ordered index of accepted events and scenes |
| `scenes/README.md` | 3 | Accepted scene record index and scene record conventions |
| `scenes/SCENE-BRIEF.md` | 4 | Reusable template for planning a scene's dramatic action |
| `arcs/README.md` | 3 | Character and ensemble arc index |
| `perspective/README.md` | 3 | Narrative mode and POV plan index |
| `continuity/README.md` | 4 | Open questions and continuity review artifacts |
| `drafts/README.md` | 4 | Unaccepted prose, alternatives, and working notes |

## Task routes

### Draft a scene
Read [draft-scene.md](instructions/draft-scene.md), `STORY.md`, the applicable perspective record, the scene brief (using [SCENE-BRIEF.md](scenes/SCENE-BRIEF.md) as a template), relevant chronology entries, and only the participating characters' relevant records.

### Review continuity
Read [review-scene.md](instructions/review-scene.md), the scene under review, its intended chronology position, relevant accepted scenes, the characters' knowledge and state at that point, and any open continuity issues.

### Accept a scene
Read [accept-scene.md](instructions/accept-scene.md). Promote only the exact author-approved version into the accepted scene records and update the chronology. Character updates remain a separate stage.

### Update character continuity
Read [update-character.md](instructions/update-character.md), the accepted event, and only the affected character records. Update only what the event supports.

## Canonical ownership

- Character identity and psychology live in the character workspace.
- Story membership lives in `cast/README.md`.
- Accepted scene events live in their scene records.
- Chronology is an index of accepted events, not a second event database.
- Character-specific memories and interpretations live in character records.
- Scene briefs own immediate dramatic action and are planning artifacts, not accepted canon by themselves.
- Drafts and review notes are not canon.

## Cross-workspace links

Use stable character IDs and explicit relative paths or repository-relative paths. If a linked character workspace is unavailable, do not invent its contents. Record the missing reference as unresolved.
