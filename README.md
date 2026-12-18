# Project Chloe

Project Chloe is a model-independent character intelligence and continuity framework for AI-assisted fiction writing. Its primary purpose is to help AI systems write believable, psychologically coherent characters and maintain continuity across scenes, chapters, story arcs, and books. The same character foundation can also support interactive roleplay and character simulation.

The central idea is simple:

> The character is the persistent entity. The dossier is the navigable interface to that entity. The model is replaceable.

A character is not a prompt or a biography. They are a structured body of established facts, subjective beliefs, experiences, memories, relationships, capabilities, and changing circumstances. An AI writing system should consult the relevant parts of that body of information when composing a scene, rather than load an ever-growing transcript into every generation.

Project Chloe is intended to support casts of interconnected characters, not merely isolated character chatbots. Characters can share events and relationships while retaining distinct knowledge, memories, interpretations, motives, and narrative significance.

## Primary and secondary uses

**Primary: narrative writing.** Support character-aware prose, dialogue, interiority, point of view, scene composition, multi-character interactions, long-form continuity, and character development.

**Secondary: interactive portrayal.** Reuse the same persistent character model for roleplay, conversational interaction, improvisational scenes, and simulation. These are alternate modes of presenting and interacting with characters, not the organizing purpose of the data model.

Narrator, narrative perspective, and authorial knowledge are separate from character identity. The framework should accommodate first-person, third-person limited, third-person omniscient, rotating viewpoints, unreliable narration, and dramatic irony without granting characters knowledge they have not acquired.

## Project status

**Foundation / design phase.** This repository currently defines the character data model, authoring conventions, and a reusable Markdown-first character template. Runtime tooling will follow only after the underlying model is coherent.

## Start here

- [System architecture](docs/CHARACTER_SYSTEM.md) — concepts, boundaries, and operating model.
- [Character template](templates/character/) — copy this directory to begin a character.
- [Data conventions](docs/DATA_CONVENTIONS.md) — canon status, provenance, memory, and state rules.

## Design principles

- Optimize first for fiction writing, narrative continuity, and character development.
- Treat characters as members of a cast embedded in stories and shared worlds.
- Keep character identity, narrator, point of view, and authorial knowledge distinct.
- Human-readable and editable first.
- Model and provider independent.
- Persistent identity separated from temporary state.
- Character knowledge separated from world canon and author knowledge.
- Experiences preserved as records; memories are derived, subjective, and selective.
- No silent promotion of AI suggestions or inferences into canon.
- Retrieve context selectively for the current writing task.
- Keep the initial system boring: Markdown and JSON before databases, embeddings, or agent frameworks.

## Non-goals for the first milestone

This foundation is not yet a prose-generation application, story planner, roleplay client, autonomous agent framework, vector database, or full character simulation engine. The character model should make these possible without prematurely committing the project to any one interface or model provider.
