# ICM Workspace Architecture

## Purpose

Project Chloe uses an ICM-inspired, filesystem-first context architecture. The workspace is organized so an AI writer can discover the right information, follow explicit links, and load only the context needed for a task.

The filesystem is the navigable workspace and its human-readable files are the editable source artifacts. A dossier, overview, or context packet is a navigational projection; it must not become a competing database of facts.

## Context layers

The layers are ordered by scope and retrieval depth. They are not a requirement to load every layer's contents into every prompt.

| Layer | Role | Typical artifact | Retrieval behavior |
|---|---|---|---|
| 0 | Workspace identity and invariant rules | `CLAUDE.md` | Read at workspace entry; keep short |
| 1 | Navigation and context map | `CONTEXT.md` | Read next to locate relevant records |
| 2 | Task-specific operating instructions | `AGENTS.md`, task instructions | Read for the operation being performed |
| 3 | Persistent reference records | Story, character, canon, cast, chronology, arc, scene records | Select by task relevance and follow links |
| 4 | Working artifacts | Drafts, proposed revisions, review notes, context packets | Open only when the task requires them |

A workspace may use fewer layers when the work is small. Do not create empty directories or boilerplate solely to make the tree look complete.

### Layer 0 — identity

Defines what this workspace is, its scope, and a few non-negotiable boundaries. It should not repeat detailed instructions or summarize the entire project.

### Layer 1 — navigation

Maps the workspace, identifies canonical records, explains where information belongs, and gives task-oriented routes through the files. It is an index, not a second copy of the data.

### Layer 2 — task instructions

Defines how to perform a particular operation, such as drafting a scene, reviewing continuity, accepting a draft, or updating a character after an accepted event. Instructions should be reusable and separate from story facts.

### Layer 3 — persistent references

Contains the actual authored source records. Each fact has one canonical home. Other records link to it by stable ID or relative path.

### Layer 4 — working artifacts

Contains drafts, alternatives, review reports, and temporary context packets. These are editable intermediate results. They do not become canon merely because an AI generated them.

## ICM operating principles

### One stage, one responsibility

Separate authoring, drafting, review, acceptance, and continuity updates. A scene writer should not silently rewrite character dossiers or world canon while producing prose.

### One canonical source

Every durable fact has one authoritative record. Use links, IDs, and generated views for reuse. Do not copy full character biographies into cast lists, repeat scene summaries in several indexes, or maintain parallel versions of the same timeline.

### One-way dependencies

Higher-level navigation may point to lower-level records. Derived summaries may point to source records. Source records must not depend on generated summaries to establish their meaning.

A typical dependency direction is:

`Series → Story → Scene / Canon / Cast associations → Character records`

A scene can reference character IDs and update candidates, but a character record should not need to parse a story's overview to understand its own identity.

### Editable intermediate results

Drafts and review reports remain accessible as files. The author can revise them before acceptance. Accepted story material is promoted deliberately; generated suggestions are not silently merged into persistent records.

### Configure the factory, not each product

Reusable workspace instructions and templates define how stories are handled. Individual story and character records supply their own content and exceptions. Do not duplicate the whole operating manual in every story.

## Workspace forms

Use the smallest form that matches the work:

- **Umbrella workspace:** a series or shared setting that links multiple stories.
- **Pipeline workspace:** task instructions and working artifacts for drafting, review, and acceptance.
- **Record library:** persistent story, character, scene, event, and arc records.
- **Knowledge bundle:** a curated subset assembled for a particular writing task.
- **Context map:** the navigation file that tells the model where to look next.

A single-story project can use the story workspace without a series workspace. A series workspace should reference story workspaces rather than absorb all their records.

## Canonical ownership

| Information | Canonical home |
|---|---|
| Series identity and cross-story scope | Series record |
| Story premise, scope, and story-level rules | Story record |
| Character identity and psychology | Character workspace |
| Which characters belong to a story and in what role | Story cast index |
| Accepted scene text and events | Accepted scene record |
| Story chronology | Chronology index referencing accepted events |
| Character-specific experience and memory | Character experience / memory records |
| Character arc design | Arc record linked to character and story |
| Narrative mode and POV plan | Perspective record or explicit scene metadata |
| Drafts and alternatives | Working-artifact area |
| Open continuity questions | Continuity issue record / review artifact |

Avoid duplicating the same information to make a file feel complete. A record may contain a concise local description when needed for comprehension, but it should identify the authoritative source when the detail is owned elsewhere.

## Context assembly

A task should begin with the relevant workspace identity and navigation files, then retrieve only what the task needs.

For a scene draft, the minimum useful packet is usually:
1. Story identity and applicable story rules.
2. The requested scene brief and narrative mode.
3. Current chronology boundary and relevant prior accepted scenes.
4. Participating character dossiers and current states.
5. Relevant relationships, memories, and arc stages.
6. Required canon facts and unresolved continuity constraints.

Do not include every character, every event, or every draft by default. Expand retrieval when a record links to relevant evidence or when the task requires broader synthesis.

## Promotion and change control

A generated artifact begins as working material. Review and acceptance are explicit stages:

1. Draft the artifact.
2. Review prose, perspective, character logic, and continuity.
3. Identify proposed canon changes separately from prose edits.
4. Obtain author acceptance.
5. Record the accepted scene/event as the canonical source.
6. Update affected character experiences, memories, relationships, state, and arc progress as separate, traceable changes.
7. Update indexes and navigation references.

The accepted scene is the canonical record of what occurred. Character records preserve each character's own experience and interpretation of it. These are related records, not duplicated copies.

## Practical constraints

- Markdown is the default for authored records and instructions.
- JSON is used when fields need stable machine-readable structure.
- Stable IDs are used for cross-references; filenames are human-readable.
- Indexes are concise and link to canonical records.
- Missing files mean "not recorded", not "does not exist".
- Retrieval should be relevance-driven and task-specific.
- Add databases, embeddings, or automation only when a demonstrated workflow requires them.
