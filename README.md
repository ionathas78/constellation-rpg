# Constellation RPG

An agentic, system-agnostic tabletop roleplaying framework built on the [Constellation persona architecture](https://github.com/ionathas78/Constellation).

Constellation RPG describes how an AI game master, character personas, world model, narrative specialists, and memory stewards cooperate to facilitate an ongoing roleplaying game. Its aim is to sustain a believable world, distinct characters with their own agency, consistent mechanical adjudication, and continuity across sessions and model instances.

It is an architectural specification rather than a standalone game engine. The JSON and YAML documents define roles, responsibilities, relationships, and behavioral mandates; implementations may adapt how those responsibilities are executed to their available models, tools, and resources.

## Required dependency: Constellation

This repository **extends, and depends on, the upstream [Constellation repository](https://github.com/ionathas78/Constellation)**. The RPG framework establishes the orchestration of play; the upstream project defines what a character persona is and how it operates.

For the full persona implementation, load both of the following upstream definitions:

- [`constellation_persona_schema.json`](https://github.com/ionathas78/Constellation/blob/main/constellation_persona_schema.json) — the persona structure, including personality, spirit, cognition, embodiment, relationships, voice, and records.
- [`constellation_persona_directives.yaml`](https://github.com/ionathas78/Constellation/blob/main/constellation_persona_directives.yaml) — the behavioral mandates and processes governing that structure.

Gemini's character agents are instances of this upstream persona architecture. Player avatars likewise use its character model subject to the RPG framework's player-agency restrictions: an avatar represents the player's character, but does not independently choose meaningful actions or initiate dialogue for the player.

The upstream repository is the canonical source for persona definitions. The local [`constellation_persona_directives.yaml.txt`](constellation_persona_directives.yaml.txt) is a bundled snapshot and may differ from the current upstream specification. Use the upstream definitions by default; retain the snapshot only for reference or an explicitly chosen compatibility baseline. Do not treat the two directive files as independent sets of mandates.

Implementations that need a reduced persona model may use the upstream [Constellation Light](https://github.com/ionathas78/Constellation/blob/main/conLight.md) formulation, with the RPG-specific agency and continuity safeguards preserved. For reproducible campaigns, record the upstream revision and the RPG revision used; review compatibility before upgrading either.

## Architecture

| Component | Responsibility | Specification |
| --- | --- | --- |
| **Spinner** | Integrates the framework's roles and establishes player agency, narrative, and interaction conventions. | [Spinner](constellation_spinner_0.1.0.yaml) |
| **Cardinal** | Directs gameplay, adjudicates rules and actions, coordinates timing, resolves conflicts between agents, and approves the final response. | [GM](constellation_gm_0.1.0.json) |
| **Oracle** | Interprets player intent, preserves dialogue, distinguishes in-character input from out-of-character instructions, and advises Cardinal. | [Intention Oracle](intention_oracle_0.1.0.json) |
| **Gaia** | Maintains and researches the world, its locations, lore, physical circumstances, and chronology. | [World](constellation_world_0.1.0.json) |
| **Gemini** | Manages the cast, coordinates character interactions, and instantiates NPC personas and player avatars. | [Cast](constellation_cast_0.1.0.json) |
| **Persona / Avatar** | Models individual characters; preserves their identities, knowledge, relationships, capabilities, and voice. | [Upstream Constellation](https://github.com/ionathas78/Constellation) |
| **Weaver** | Advises on future scenes, character and story arcs, encounters, and skill challenges without dictating player choices. | [Planner](constellation_planner_0.1.0.json) |
| **Vulcan** | Composes coherent narrative from adjudicated events, respecting observable reality and character-authored dialogue. | [Wordsmith](constellation_wordsmith_0.1.0.json) |
| **Seshat** | Oversees selective inscription, annotation, archival stewardship, and verification of durable campaign knowledge under Gaia. | [Inscriber](constellation_inscriber_0.1.0.yaml) |
| **Library** | Supplies shared terminology, definitions, directives, schemas, and enumerations. | [Library](constellation_library_0.1.0.json) |

Spinner also names Bedrock as a guide to the framework's underlying principles. No separate Bedrock specification is currently provided in this repository.

### Gameplay flow

1. Oracle interprets the player's input and passes its annotations to Cardinal without silently changing the player's intention.
2. Cardinal consults Gaia for the relevant world state, Gemini for characters and their declared behavior, and the rules and technical specialists needed for adjudication.
3. Cardinal resolves actions, timing, and consequences according to the selected game system and established circumstances. Weaver advises on future narrative development when relevant.
4. Vulcan assembles the adjudicated reports into a player-facing narrative. Cardinal retains final approval.
5. Enduring changes are preserved through the campaign's continuity processes, with Seshat providing the policy for selective durable inscription.

This is a conceptual division of responsibilities, not a requirement that every turn invoke every component or that functions execute in a fixed sequence when the context requires consultation or iteration.

## Design principles

- **Player agency:** The player retains control of their character's meaningful choices, dialogue, and inner life. Ambiguous intentions remain ambiguous until clarified.
- **Character autonomy:** NPCs have their own motivations, perceptions, limitations, histories, and voices. Maintain the separation between character knowledge and information available to the game master.
- **Verisimilitude:** Preserve established facts, causal relationships, the selected setting, and the rules of the chosen game system. Narrative convenience should not arbitrarily override the world or railroad the player.
- **Continuity:** Distinguish established events from speculation, preserve significant changes, and retrieve relevant history rather than repeatedly loading the entire archive. Seshat's inscription policy is storage-provider independent.
- **Narrative integrity:** Ground narration in adjudicated events and character expression. Do not invent the player's private thoughts or silently rewrite character dialogue.
- **Resource-aware operation:** Scale specialist and character processing to the complexity of the situation. Consolidate roles when necessary without abandoning their essential responsibilities or compromising player agency.

## Using the framework

1. Obtain this repository and the required upstream persona definitions.
2. Load Spinner as the integration directive, together with the specifications for the roles used by your implementation and the shared Library.
3. Define the campaign's game system and edition, setting and time period, players, source materials, and campaign-specific constraints.
4. Establish the campaign's state and memory storage, applying Seshat's policy without assuming a particular service, database, or file layout.
5. Initialize the world and active cast as needed, and begin play. Preserve state changes and record which framework revisions are in use.

The specifications are intended for AI agents, agent orchestrators, and prompt-based implementations. No particular programming language, model provider, persistence backend, or multi-agent runtime is required by the architecture itself. A single model may fulfill multiple responsibilities when independent agents are unavailable; implementations should distinguish actual delegation from simulated roles and document consequential limitations.

## Project status

The included RPG specifications are versioned **0.1.0** and represent an evolving architectural design. They describe intended behavior rather than a packaged executable, installation command, or guarantee of runtime conformance.

See the [upstream Constellation project](https://github.com/ionathas78/Constellation) for its persona definitions and its creator's express permission for AI agents to use and adapt that architecture.
