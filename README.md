# Project Chloe

Project Chloe is a model-independent framework for creating, maintaining, and portraying persistent fictional characters.

The central idea is simple:

> The character is the persistent entity. The dossier is the navigable interface to that entity. The model is replaceable.

A character is not a prompt or a biography. They are a structured body of established facts, subjective beliefs, experiences, memories, relationships, capabilities, and changing circumstances. An AI portrayal should consult the relevant parts of that body of information rather than load an ever-growing transcript into every interaction.

## Project status

**Foundation / design phase.** This repository currently defines the character data model, authoring conventions, and a reusable Markdown-first character template. Runtime tooling will follow only after the underlying model is coherent.

## Start here

- [System architecture](docs/CHARACTER_SYSTEM.md) — concepts, boundaries, and operating model.
- [Character template](templates/character/) — copy this directory to begin a character.
- [Data conventions](docs/DATA_CONVENTIONS.md) — canon status, provenance, memory, and state rules.

## Design principles

- Human-readable and editable first.
- Model and provider independent.
- Persistent identity separated from temporary state.
- Character knowledge separated from world canon and author knowledge.
- Experiences preserved as records; summaries are derived views.
- No silent promotion of AI suggestions or inferences into canon.
- Retrieve context selectively; do not load everything by default.
- Keep the initial system boring: Markdown and JSON before databases, embeddings, or agent frameworks.

## Non-goals for the first milestone

This foundation is not yet a roleplay client, autonomous agent framework, vector database, or full character simulation engine. Those may become consumers of this data model later.