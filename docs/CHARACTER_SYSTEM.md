# Character Dossier System

## 1. Core model

A persistent character is represented by several related kinds of information:

| Domain | What it represents | Typical change rate |
|---|---|---|
| Identity | Who this person is: name, background, appearance, stable traits | Low |
| Psychology | Motivations, values, fears, beliefs, conflicts, coping patterns | Low to medium |
| Knowledge | What the character knows, can do, and believes they know | Medium |
| Relationships | The character's perspective on other people and their shared history | Medium to high |
| Experiences | Specific events the character lived through or learned about | Append-only in principle |
| Memory | What the character retains, how they interpret it, and how readily they recall it | Continuous |
| State | Current condition, emotions, goals, location, and immediate circumstances | High |
| Behavior | Habits, social patterns, decision tendencies, voice, and mannerisms | Medium |

These are separate because they answer different questions. A character's stable disposition is not the same thing as their mood today. A fact in world canon is not automatically something a character knows. An event is not the same thing as the character's memory or interpretation of it.

## 2. The three layers

### Character record

The persistent source material: identity, psychology, knowledge, relationships, experiences, and authored constraints.

### Character state

A snapshot of what is true now: current physical and emotional condition, active goals, location, immediate concerns, and situational relationships. State is expected to change frequently.

### Portrayal context

A temporary, task-specific packet assembled for a particular interaction. It contains only the relevant character information, memories, relationship context, world facts, and current state. It is not itself canonical data.

The model receives portrayal context, produces a response or action, and may propose updates. Durable updates are recorded separately under the rules in this repository.

## 3. Truth, belief, and knowledge boundaries

Every meaningful statement should be understood in context:

- **World fact:** established by the author or authoritative world record.
- **Character knowledge:** information this character has actually acquired.
- **Character belief:** what the character thinks is true, whether accurate or not.
- **Character inference:** a conclusion the character has drawn from available evidence.
- **Rumor:** information received from an uncertain source.
- **Secret:** information intentionally withheld from specified people.
- **Author note:** information available to the creator but not necessarily to the character.

Do not collapse these categories. A character may be wrong, deceived, uninformed, or uncertain. The portrayal system must preserve that possibility.

Knowledge records should identify how information was acquired when it matters: direct experience, observation, conversation, document, instruction, inference, or rumor.

## 4. Canon and change control

Information carries an editorial status:

- **Established:** approved canon. Treat as authoritative unless explicitly revised.
- **Proposed:** an idea awaiting author approval. Do not portray it as fact.
- **Inferred:** a plausible interpretation derived from established material. Keep it qualified.
- **Deprecated:** retained for history but superseded by a later decision.

AI-generated additions are proposals by default. An AI may describe a plausible reaction or interpretation during a scene, but it must not silently invent formative history, permanent traits, relationship milestones, or world facts.

A character may change. Change should be supported by experience, reflection, repetition, or a meaningful turning point—not by a single convenient generation.

## 5. Memory and experience

An experience record preserves what happened. A memory record captures what the character retained and how they understand it. These are related but not identical.

A useful experience record includes:
- When and where it happened.
- Participants and relevant witnesses.
- Observable events, distinguished from interpretation.
- What this character perceived and could reasonably know.
- Emotional response and immediate consequences.
- Any knowledge acquired.
- Relationship effects and unresolved questions.
- Links to related records.

Memory is selective. Characters may forget details, misremember, reinterpret events, or attach different emotional significance to the same event. Do not treat a transcript as a character's memory.

Keep original event records. Summaries and memory indexes are navigational aids, not replacements for source records.

## 6. Relationships are perspective-specific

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

## 7. Context retrieval

Do not load the entire character folder for every response.

A portrayal request should identify the current task and retrieve context in roughly this order:

1. Immediate scene and current state.
2. Relevant participants and relationship records.
3. Relevant recent and formative experiences.
4. Applicable identity and psychological patterns.
5. Character knowledge relevant to the subject.
6. World facts the character has access to.
7. Voice and behavioral examples when dialogue is required.

Retrieval is relevance-driven, not a fixed requirement to include every category. A short casual exchange should not need a full childhood history.

The resulting context packet should distinguish authoritative facts from beliefs, uncertainty, and author-only information.

## 8. Update lifecycle

After an interaction, the system may identify candidate updates:

1. Record a durable event if something meaningful occurred.
2. Record what the character actually perceived or learned.
3. Identify immediate emotional and physical effects.
4. Propose changes to goals, beliefs, or relationship interpretations.
5. Update current state when the scene warrants it.
6. Preserve unresolved ambiguity.
7. Mark uncertain or AI-originated changes as proposed until approved under the project's canon policy.

Not every line of dialogue deserves a memory entry. Prefer durable, consequential information over transcript accumulation.

## 9. Multiple characters and shared worlds

World canon and character knowledge are separate scopes.

A shared world may define places, events, institutions, and objective facts. Each character has their own knowledge, memories, interpretations, and secrets. Shared events can link to multiple character experience records without making those records identical.

A character dossier should be portable between compatible worlds only when its world-specific references and assumptions are resolved. A character's identity must not accidentally absorb facts from another isolated setting.

## 10. Implementation sequence

The initial implementation is deliberately file-based:

1. Markdown for human-authored records and instructions.
2. JSON for small, structured, frequently changing state.
3. Explicit links and indexes for navigation.
4. Validation conventions before automated mutation.
5. SQLite only when structured queries or concurrent updates justify it.
6. Semantic/vector retrieval only when measured retrieval failures justify it.

The filesystem is the source material, not a magical database. If the project later needs transactional updates, graph queries, or multi-user concurrency, introduce the smallest appropriate data service without changing the conceptual model.

## 11. Success criteria

The foundation is useful when a creator can:
- Understand a character without reading a conversation transcript.
- Find the source for an important claim about that character.
- Tell what the character knows versus what the author knows.
- Portray the character consistently across different models.
- Record a meaningful experience without rewriting the biography.
- Change current state without corrupting stable identity.
- Compare two characters' different perspectives on a shared event.
- Review and approve AI-proposed changes before they become canon.