# Character Dossier System

## 1. Purpose and priority

This is primarily a character development and narrative continuity system for fiction writing. It should help an author create believable characters, understand their psychology, plan and evaluate character arcs, write scenes, and preserve continuity across a book or larger story.

Interactive roleplay and in-character simulation are secondary uses. They should be possible because the same underlying character records can support them, not because the project treats every character as an autonomous roleplay agent.

The author is the primary decision-maker. The story is the primary context. AI models are replaceable tools for analysis, drafting, revision, and optional portrayal.

## 2. Core model

A persistent character is represented by several related kinds of information:

| Domain | What it represents | Typical change rate |
|---|---|---|
| Identity | Who this person is: name, background, appearance, stable traits | Low |
| Psychology | Motivations, values, fears, beliefs, conflicts, coping patterns | Low to medium |
| Knowledge | What the character knows, can do, and believes they know | Medium |
| Relationships | The character's perspective on other people and their shared history | Medium to high |
| History | Personal chronology, formative experiences, and background | Append / revise with care |
| Experiences | Specific events the character lived through or learned about | Append-only in principle |
| Memory | What the character retains, how they interpret it, and how readily they recall it | Continuous |
| Character arc | Meaningful change, resistance to change, and the pressures driving it | Across narrative time |
| State | Current condition, emotions, goals, location, and immediate circumstances | High |
| Behavior | Habits, social patterns, decision tendencies, voice, and mannerisms | Medium |

These are separate because they answer different questions. A character's stable disposition is not the same thing as their mood today. A fact in world canon is not automatically something a character knows. An event is not the same thing as the character's memory or interpretation of it. A character arc is not simply a list of changing traits: it is the meaningful relationship between a person, their internal conflicts, and the events that pressure them.

## 3. The three layers

### Character record

The persistent source material: identity, psychology, knowledge, relationships, history, experiences, memories, behavior, and authored constraints.

### Narrative context

The story-level material needed to understand the character's place in the work: setting, chronology, plot events, scene sequence, point of view, narrative structure, and the information available to the reader at a given point.

### Working context

A temporary, task-specific packet assembled for a writing or portrayal task. It may include character records, the relevant story and scene context, continuity constraints, and the specific question being worked on. It is not itself canonical data.

For example, a scene-writing task may need a character's current goal, relevant relationship history, a formative memory, the scene's point of view, and what the reader has already been told. It usually does not need the character's entire dossier.

## 4. Truth, belief, knowledge, and narrative knowledge

Keep these perspectives distinct:

- **World fact:** established by the author or authoritative world record.
- **Character knowledge:** information this character has actually acquired.
- **Character belief:** what the character thinks is true, whether accurate or not.
- **Character inference:** a conclusion the character has drawn from available evidence.
- **Rumor:** information received from an uncertain source.
- **Reader knowledge:** information the narrative has revealed to the reader by a particular point.
- **Author knowledge:** information the author knows, including planned revelations and facts not yet disclosed.
- **Secret:** information intentionally withheld from specified characters, the reader, or both.

These distinctions are essential to dramatic irony, mystery, unreliable narration, suspense, and coherent characterization. A character must not act on information they have not acquired. A scene must not accidentally reveal information the narrative is meant to withhold. The reader may know something a character does not, or a character may know something the reader has not yet been told.

When useful, record when and how knowledge was acquired and when it is revealed to the reader. Do not collapse chronology of events, character discovery, and narrative disclosure into one timeline.

## 5. Character psychology and development

Characterization should describe a person, not prescribe a performance.

A useful character model captures:
- Wants, needs, goals, values, fears, and aversions.
- Contradictions between stated values, self-image, and actual behavior.
- Coping mechanisms, defenses, vulnerabilities, and emotional patterns.
- Assumptions and beliefs about themselves, other people, and the world.
- Strengths, limitations, blind spots, and misconceptions.
- Pressures that can provoke change, and reasons the character resists it.

A character arc tracks meaningful development in relation to these elements. It should distinguish the character's starting condition, pressures and choices, turning points, setbacks, and possible outcomes. Do not assume every character must improve, become self-aware, or complete a conventional positive transformation. Stagnation, corruption, disillusionment, regression, and unresolved change can all be intentional arcs.

Keep the character record descriptive and evidence-aware. A planned arc is an authorial intention, not a guarantee that every scene has already happened.

## 6. Canon and change control

Information carries an editorial status:

- **Established:** approved canon. Treat as authoritative unless explicitly revised.
- **Proposed:** an idea awaiting author approval. Do not portray it as fact.
- **Inferred:** a plausible interpretation derived from established material. Keep it qualified.
- **Deprecated:** retained for history but superseded by a later decision.

AI-generated additions are proposals by default. An AI may suggest a plausible reaction, scene beat, motivation, or interpretation, but it must not silently invent formative history, permanent traits, relationship milestones, plot events, or world facts.

A character may change. Change should be supported by experience, reflection, repetition, or a meaningful turning point—not by a single convenient generation. The author may deliberately revise canon, but revisions should not silently erase the prior state or its consequences.

## 7. Memory and experience

An experience record preserves what happened. A memory record captures what the character retained and how they understand it. These are related but not identical.

A useful experience record includes:
- When and where it happened.
- Participants and relevant witnesses.
- Observable events, distinguished from interpretation.
- What this character perceived and could reasonably know.
- Emotional response and immediate consequences.
- Any knowledge acquired.
- Relationship effects and unresolved questions.
- Links to related records and relevant story events.

Memory is selective. Characters may forget details, misremember, reinterpret events, or attach different emotional significance to the same event. Do not treat a transcript as a character's memory.

Keep original event records. Summaries and memory indexes are navigational aids, not replacements for source records.

## 8. Relationships are perspective-specific

A relationship is not merely a label such as friend, rival, or partner. It is a changing, asymmetric model of how one character understands another.

A relationship record may include:
- Current characterization of the relationship.
- Trust, affection, resentment, dependence, familiarity, and tension where useful.
- What the character believes about the other person.
- What the character wants or expects from them.
- Significant shared experiences.
- Known disagreements, secrets, and misunderstandings.
- Evidence and confidence behind important judgments.

Two characters can experience the same event and remember or interpret it differently. Their records should not be forcibly synchronized.

## 9. Narrative continuity and arcs

Character records must connect to the story without becoming a duplicate of the manuscript.

The narrative layer should be able to track:
- Story chronology and the order in which scenes are presented.
- Major plot events and their consequences.
- Character presence, location, condition, and knowledge at relevant points.
- Character goals and relationship changes over the course of the story.
- Point of view and information disclosed to the reader.
- Planned revelations, secrets, foreshadowing, and unresolved threads.

A character's arc should be traceable through events and choices. The system should help identify continuity errors, unsupported changes, forgotten consequences, and scenes that contradict established characterization. It should not impose a formula or decide what the story ought to mean.

## 10. Context retrieval

Do not load the entire character folder or manuscript for every task.

Retrieval depends on the task:
- **Character development:** relevant identity, psychology, history, beliefs, contradictions, and arc intentions.
- **Scene drafting:** scene brief, point of view, current circumstances, goals, relevant relationships, knowledge boundaries, and necessary memories.
- **Scene critique:** scene text, established characterization, arc trajectory, continuity facts, and intended effect.
- **Continuity check:** relevant chronology, prior events, character state, knowledge acquisition, and reader disclosure.
- **Interactive portrayal:** current scene and state, participants, relevant relationships, knowledge, memories, and voice.

The resulting working context should distinguish authoritative facts from beliefs, uncertainty, author-only information, and proposals.

## 11. Update lifecycle

After a writing or interactive session, the system may identify candidate updates:

1. Record a durable story event if one has become established.
2. Record what each involved character perceived or learned.
3. Identify immediate emotional, physical, and relational effects.
4. Propose changes to goals, beliefs, or relationship interpretations.
5. Update current state when the story chronology warrants it.
6. Update arc progress only when supported by actual events and choices.
7. Track what the reader has been shown, if disclosure changed.
8. Preserve unresolved ambiguity.
9. Keep AI-originated changes proposed until approved under the project's canon policy.

Not every line of dialogue deserves a permanent record. Prefer durable, consequential information over transcript accumulation. Draft text is not automatically canon; the author decides what enters the story.

## 12. Multiple characters and shared worlds

World canon and character knowledge are separate scopes.

A shared world may define places, events, institutions, and objective facts. Each character has their own knowledge, memories, interpretations, and secrets. Shared events can link to multiple character experience records without making those records identical.

Reader knowledge is also distinct from character knowledge. A story can reveal the same fact to the reader and different characters at different times.

## 13. Implementation sequence

The initial implementation is deliberately file-based:

1. Markdown for human-authored records and instructions.
2. JSON for small, structured, frequently changing state.
3. Explicit links and indexes for navigation.
4. Narrative chronology and disclosure tracking where the story requires it.
5. Validation conventions before automated mutation.
6. SQLite only when structured queries or concurrent updates justify it.
7. Semantic/vector retrieval only when measured retrieval failures justify it.

The filesystem is the source material, not a magical database. If the project later needs transactional updates, graph queries, or multi-user concurrency, introduce the smallest appropriate data service without changing the conceptual model.

## 14. Success criteria

The foundation is useful when an author can:
- Understand a character without reading a conversation transcript.
- Develop a character beyond a list of traits or a biography.
- Trace a character's arc through meaningful events and choices.
- Find the source for an important claim about that character.
- Tell what the character knows versus what the reader and author know.
- Draft and revise scenes while preserving voice, perspective, and continuity.
- Record a meaningful experience without rewriting the biography.
- Change current state without corrupting stable identity or story history.
- Compare two characters' different perspectives on a shared event.
- Review and approve AI-proposed changes before they become canon.
- Reuse the same character records for interactive portrayal when desired.