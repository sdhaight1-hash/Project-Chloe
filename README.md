# Project Chloe

Project Chloe is a model-independent system for developing, documenting, and maintaining fictional characters for books and stories. Its primary purpose is to support the authoring process: creating dimensional characters, exploring their psychology, planning and tracking character arcs, writing scenes, and preserving continuity across a narrative.

Interactive roleplay and in-character simulation are supported secondary uses of the same character foundation. They are not the project's organizing purpose.

The central idea is simple:

> The character is the persistent entity. The dossier is the navigable interface to that entity. The model is replaceable.

A character is not a prompt or a biography. They are a structured body of established facts, subjective beliefs, experiences, memories, relationships, capabilities, motivations, contradictions, and changing circumstances. The dossier should help an author understand and develop that person, while also providing enough grounded context to portray them interactively when desired.

## Project status

**Foundation / design phase.** This repository currently defines the character data model, authoring conventions, and a reusable Markdown-first character template. Runtime tooling will follow only after the underlying model and writing workflows are coherent.

## Primary workflows

- **Character creation and development:** build a psychologically coherent person with a history, motivations, contradictions, relationships, capabilities, and limitations.
- **Narrative planning:** develop character arcs, turning points, conflicts, and the effects of plot events on each character.
- **Scene writing and revision:** use character context to draft, evaluate, and revise scenes while preserving voice, perspective, and continuity.
- **Continuity management:** track what happened, what each character knows or believes, what the reader knows, and what remains deliberately unrevealed.
- **Interactive portrayal:** use the same records to roleplay or simulate a character without rebuilding them as a separate chatbot persona.

## Start here

- [System architecture](docs/CHARACTER_SYSTEM.md) — concepts, boundaries, and operating model.
- [Narrative workflow](docs/NARRATIVE_WORKFLOW.md) — how the dossier supports fiction writing.
- [Character template](templates/character/) — copy this directory to begin a character.
- [Data conventions](docs/DATA_CONVENTIONS.md) — canon status, provenance, memory, and state rules.

## Design principles

- The author and the story are the primary users; interactive portrayal is a secondary consumer.
- Human-readable and editable first.
- Model and provider independent.
- Persistent identity separated from temporary state and narrative circumstances.
- Character knowledge separated from world canon, reader knowledge, and author knowledge.
- Experiences preserved as records; summaries are derived views.
- Character arcs represent meaningful change over narrative time.
- No silent promotion of AI suggestions or inferences into canon.
- Retrieve context selectively; do not load everything by default.
- Keep the initial system boring: Markdown and JSON before databases, embeddings, or agent frameworks.

## Non-goals for the first milestone

This foundation is not yet a writing application, plot generator, roleplay client, autonomous agent framework, vector database, or full character simulation engine. Those may become tools built on top of the same character and narrative model later.