# Story Context Map

This is the navigation layer for one story. Read it after `CLAUDE.md`. Do not load every linked record by default.

## Workspace map

| Path | Layer | Responsibility |
|---|---:|---|
| `STORY.md` | 3 | Canonical story identity, premise, scope, and story-level rules |
| `AGENTS.md` | 2 | Reusable drafting, review, and acceptance procedures |
| `cast/README.md` | 3 | Story membership and links to character workspaces |
| `canon/README.md` | 3 | Story-specific established facts and source links |
| `chronology/README.md` | 3 | Ordered index of accepted events and scenes |
| `scenes/README.md` | 3 | Accepted scene record index |
| `arcs/README.md` | 3 | Character and ensemble arc index |
| `perspective/README.md` | 3 | Narrative mode and POV plan index |
| `continuity/README.md` | 4 | Open questions and continuity review artifacts |
| `drafts/README.md` | 4 | Unaccepted prose, alternatives, and working notes |

## Task routes

### Draft a scene
Read `STORY.md`, the relevant task instructions in `AGENTS.md`, the applicable perspective record, the scene brief, relevant chronology entries, and only the participating characters' relevant records.

### Review continuity
Read the scene under review, its intended chronology position, relevant accepted scenes, the characters' knowledge and state at that point, and any open continuity issues.

### Accept a scene
Review the final draft and its proposed canon changes. On author approval, promote the scene into the accepted scene records and update the chronology and affected character records. Keep the draft or revision history according to the project's retention policy.

### Update a character arc
Read the arc record, relevant accepted events, and the character's current psychology, experience, and state. Record evidence and distinguish planned development from development that has actually occurred.

## Canonical ownership

- Character identity and psychology live in the character workspace.
- Story membership lives in `cast/README.md`.
- Accepted scene events live in their scene records.
- Chronology is an index of accepted events, not a second event database.
- Character-specific memories and interpretations live in character records.
- Drafts and review notes are not canon.

## Cross-workspace links

Use stable character IDs and explicit relative paths or repository-relative paths. If a linked character workspace is unavailable, do not invent its contents. Record the missing reference as unresolved.
