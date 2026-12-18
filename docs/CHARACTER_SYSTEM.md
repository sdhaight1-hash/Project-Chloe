# Character Intelligence and Narrative Continuity System

## 1. Purpose and priority

Project Chloe is primarily a character intelligence and continuity framework for AI-assisted fiction writing. It exists to help an AI writer understand a cast of characters well enough to compose credible scenes, dialogue, interiority, relationships, and long-form character development without losing continuity.

Interactive roleplay and character simulation are supported secondary uses. They reuse the same persistent character records; they do not define the architecture.

The system should serve a writer working on a scene, chapter, story arc, or series. It should help answer questions such as:

- How would this character plausibly react in these circumstances, given their history and current state?
- What would they notice, misunderstand, conceal, remember, or avoid saying?
- How does their behavior differ with another particular character?
- What has changed in them over the course of the story, and what has not?
- What does the author know that this character, viewpoint character, or narrator does not?
- How can several characters participate in the same event without becoming interchangeable?

The aim is not to make characters mechanically consistent or predictable. It is to make their choices psychologically legible, context-sensitive, and continuous while leaving room for contradiction, surprise, growth, and authorial intent.

## 2. Core character model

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

Characters should be understood in relation to a cast, a story, and a world. A shared event can affect several characters differently; a relationship is not necessarily reciprocal or symmetrical; and no character should inherit another character's private knowledge merely because the author or model knows it.

## 3. The layers of the system

### Character record

The persistent source material: identity, psychology, knowledge, relationships, experiences, and authored constraints.

### Character state

A snapshot of what is true now: current physical and emotional condition, active goals, location, immediate concerns, and situational relationships. State is expected to change frequently and may be tracked at story or scene boundaries.

### Story and world context

The shared narrative environment: world facts, chronology, locations, institutions, plot events, scene records, cast membership, and story-specific canon. This information is distinct from any one character's record.

### Narrative instruction

The task-specific direction supplied by the author or writing workflow: requested scene, intended outcome, tone, genre, length, tense, narrative perspective, viewpoint character, and constraints. These are writing instructions, not character facts.

### Portrayal context

A temporary, task-specific packet assembled for a particular writing task. It contains only the relevant character records, story context, scene circumstances, memories, relationships, and narrative instructions. It is not itself canonical data.

The model receives this context and produces prose, dialogue, analysis, or a proposed narrative update. Durable updates are recorded separately under the rules in this repository.

## 4. Narrative perspective is not character identity

Keep these concepts distinct:

- **Authorial knowledge:** everything the creator knows about the story, including secrets, future events, and intended reveals.
- **World canon:** facts established as true in the fictional setting.
- **Narrator:** the narrative voice presenting the story. The narrator may be a character, an external voice, reliable, or unreliable.
- **Point of view (POV):** the perspective through which a passage or scene is experienced or filtered.
- **Viewpoint character:** the character whose perceptions, knowledge, and interiority constrain a particular viewpoint passage.
- **Character knowledge:** what an individual character has actually acquired.
- **Character belief:** what that character thinks is true, whether accurate or not.

The framework should accommodate first-person narration, third-person limited, third-person omniscient, rotating viewpoints, unreliable narration, and dramatic irony. These modes must not be hard-coded into a character's identity.

For a limited viewpoint, prose should not casually reveal another character's private thoughts or inaccessible information. Omniscient narration may access broader information when the author requests it. An unreliable narrator may distort or omit information without changing the underlying world record. The author and writing system may know a secret that neither the narrator nor the viewpoint character can disclose.

## 5. Truth, belief, and knowledge boundaries

Every meaningful statement should be understood in context:

- **World fact:** established by the author or authoritative world record.
- **Character knowledge:** information this character has actually acquired.
- **Character belief:** what the character thinks is true, whether accurate or not.
- **Character inference:** a conclusion the character has drawn from available evidence.
- **Rumor:** information received from an uncertain source.
- **Secret:** information intentionally withheld from specified people.
- **Author note:** information available to the creator but not necessarily to the narrator or any character.

Do not collapse these categories. A character may be wrong, deceived, uninformed, or uncertain. A narrator may have different access from a viewpoint character. The writing system must preserve those distinctions.

Knowledge records should identify how information was acquired when it matters: direct experience, observation, conversation, document, instruction, inference, or rumor.

## 6. Canon and change control

Information carries an editorial status:

- **Established:** approved canon. Treat as authoritative unless explicitly revised.
- **Proposed:** an idea awaiting author approval. Do not portray it as fact.
- **Inferred:** a plausible interpretation derived from established material. Keep it qualified.
- **Deprecated:** retained for history but superseded by a later decision.

AI-generated additions are proposals by default. A model may draft a plausible reaction, line of dialogue, or scene detail within the author's instructions. It must not silently invent formative history, permanent traits, relationship milestones, or world facts and treat them as established canon.

Distinguish between ephemeral creative choices and durable story changes. A sentence in a draft is not automatically a canonical event. A scene becomes part of story continuity when the author accepts it or the workflow explicitly commits it. Once accepted, consequential events can update experience, memory, relationship, knowledge, and state records.

A character may change. Change should be supported by experience, reflection, repetition, or a meaningful turning point—not by a single convenient generation. Equally, do not force a character to remain static merely to preserve a superficial trait checklist.

## 7. Memory and experience

An experience record preserves what happened in the story. A memory record captures what the character retained and how they understand it. These are related but not identical.

A useful experience record includes:
- When and where it happened in story chronology.
- Participants and relevant witnesses.
- Observable events, distinguished from interpretation.
- What this character perceived and could reasonably know.
- Emotional response and immediate consequences.
- Any knowledge acquired.
- Relationship effects and unresolved questions.
- Links to related story and character records.

Memory is selective. Characters may forget details, misremember, reinterpret events, or attach different emotional significance to the same event. Do not treat a scene transcript as a character's memory.

Keep accepted story/event records. Summaries and memory indexes are navigational aids, not replacements for source records. Different characters may retain different details and form conflicting memories of the same scene.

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

Two characters can experience the same event and remember or interpret it differently. Their records should not be forcibly synchronized. For ensemble writing, retrieve the relevant relationship perspectives for the characters present rather than flattening the cast into a single shared relationship label.

## 9. Writing-task context retrieval

Do not load the entire character folder or entire story bible for every generation.

A writing request should identify the task and retrieve context according to its needs. For a scene, a useful starting order is:

1. Author's requested scene, constraints, intended beats, and continuity boundary.
2. Story timeline, location, current situation, and relevant prior events.
3. Scene participants and their current states.
4. Relevant relationship records between participants.
5. Relevant recent and formative experiences and memories.
6. Applicable identity, psychological patterns, goals, and conflicts.
7. Knowledge each character can legitimately access.
8. Voice and behavioral examples when dialogue or close characterization is required.
9. Narrative mode: narrator, POV, viewpoint character, tense, and permitted information access.

This is a relevance guide, not a fixed checklist. A brief dialogue exchange may need little history; a major turning point may require extensive psychological and chronological context. Multi-character scenes should account for differences in what each participant knows, wants, notices, and believes.

The resulting context packet must distinguish authoritative facts from beliefs, uncertainty, and author-only information. It should also tell the model which details are binding continuity and which are open creative space.

## 10. Drafting, acceptance, and continuity updates

A practical writing lifecycle:

1. Identify the story, scene, requested narrative mode, participants, and author constraints.
2. Retrieve relevant story and character context.
3. Draft prose that respects each participant's psychology, knowledge, relationships, and current circumstances.
4. Check the draft for continuity, viewpoint leakage, knowledge violations, and unsupported canon changes.
5. Present unresolved or consequential creative choices to the author when needed.
6. Once the author accepts the scene, record its durable events and update affected character records.
7. Preserve ambiguity where the story intentionally leaves something unresolved.

Not every sentence or exchange deserves a permanent record. Prefer consequential events and durable changes over transcript accumulation. Draft text, accepted story canon, and AI-suggested alternatives must remain distinguishable.

## 11. Interactive portrayal as a secondary mode

Roleplay and interactive character simulation use the same character records, story/world facts, knowledge boundaries, and update rules. The interaction layer changes how the model receives turns and returns responses; it does not require a separate character ontology.

An interactive session may create experiences and state changes that can later be incorporated into a story, but only through an explicit continuity decision. Do not automatically merge unrelated roleplay sessions into a book's canon.

## 12. Multiple characters and shared worlds

World canon and character knowledge are separate scopes.

A shared world may define places, events, institutions, and objective facts. Each character has their own knowledge, memories, interpretations, and secrets. Shared events can link to multiple character experience records without making those records identical.

A story may contain multiple arcs, viewpoints, timelines, and even alternate or non-canonical versions of events. Scope records to the appropriate story/world continuity so that information does not leak between unrelated projects or versions.

A character dossier should be portable between compatible worlds only when its world-specific references and assumptions are resolved. A character's identity must not accidentally absorb facts from another isolated setting.

## 13. Implementation sequence

The initial implementation is deliberately file-based:

1. Markdown for human-authored records and instructions.
2. JSON for small, structured, frequently changing state.
3. Explicit links and indexes for navigation.
4. Story-level records for chronology, scenes, and shared events.
5. Validation conventions before automated mutation.
6. SQLite only when structured queries or concurrent updates justify it.
7. Semantic/vector retrieval only when measured retrieval failures justify it.

The filesystem is the source material, not a magical database. If the project later needs transactional updates, graph queries, or multi-user concurrency, introduce the smallest appropriate data service without changing the conceptual model.

## 14. Success criteria

The foundation is useful when a creator can:
- Understand a character without reading a conversation transcript.
- Write a scene involving several characters without flattening their differences.
- Maintain character voice, motivation, and continuity across a long work.
- Choose narrative perspective without changing character identity.
- Distinguish what the author, narrator, viewpoint character, and other characters know.
- Find the source for an important claim about a character or story event.
- Record a meaningful experience without rewriting the biography.
- Change current state without corrupting stable identity.
- Compare different characters' perspectives on a shared event.
- Review and approve AI-proposed changes before they become canon.
- Reuse the same character foundation for interactive portrayal without making roleplay the system's primary purpose.


## 15. Workspace and context architecture

The character model is implemented within the ICM-inspired workspace architecture described in [ICM_WORKSPACE_MODEL.md](ICM_WORKSPACE_MODEL.md). A character workspace follows the same layered approach: identity and invariant rules, navigation, task procedures, persistent character records, and temporary working artifacts.

The character workspace is not the whole story workspace. Story membership, accepted scenes, shared chronology, narrative perspective, and story-level arcs are owned by story records. Character identity, psychology, knowledge, memories, and relationship perspectives remain in the character workspace. Cross-links connect these records without copying their contents.

When writing, retrieve a task-specific subset of the story and character workspaces. Do not load every dossier or all historical material by default. Drafting, review, author acceptance, and character continuity updates remain separate stages.
