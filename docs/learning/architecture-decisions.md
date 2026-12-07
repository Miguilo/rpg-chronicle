# Architecture Decisions

Notes on structural choices: where files live, how modules connect, separation of concerns, and why.

---

### Why not use an interface/abstract class for LLM providers?
**Date:** 2026-06-09
**Context:** Discussing openai_client.py and embedder.py design
**Answer/Decision:** An abstract `EmbeddingProvider` interface would make swapping providers (OpenAI → Anthropic) clean, but it's premature when you only have one implementation. This is the YAGNI principle: don't abstract before you have a second real consumer. The cost of refactoring later is low because `embedder.py` is already the single point of change. Add the interface when: (1) you have two providers, (2) you need runtime fallback, or (3) you need a mock for testing.

---

### Steering doc should be lean — context + tech only
**Date:** 2026-06-09
**Context:** Reviewing the rpg-chronicle.md steering file after Phase 0 pipeline completion
**Answer/Decision:** Steering files should contain only what influences Kiro's behavior: project context, stack, structure, phases/checklists, schema, anti-patterns, commands, and agent rules. Educational content (concepts explained, learning questions, cost estimates) belongs in `docs/learning/` or the `helping-dev` skill — not in steering, which is read on every interaction and should stay focused.

---


### Two-level knowledge storage: vector chunks vs structured entities
**Date:** 2026-06-23
**Context:** Reviewing Phase 0-1 requirements — questioning whether entity extraction covers enough beyond characters
**Answer/Decision:** The system stores knowledge at two complementary levels: (1) **session_chunks** (vector DB) — raw transcript text split into overlapping segments, good for free-form "what happened" queries via similarity search; (2) **entities + entity_relations** (structured) — extracted named things (character, location, faction, item, event, secret, concept) and their relationships, good for graph-style queries like "who knows X?" or "what items were found?". The "event" entity type captures significant plot interactions. This two-level approach means the vector search handles narrative recall while the entity graph handles structured knowledge. Richer narrative summaries (connecting events into storylines) are deferred to Phase 3 (Graph RAG with LightRAG).

---


### Separating teaching behavior (skill) from resource recommendations (steering)
**Date:** 2026-06-23
**Context:** Deciding how to integrate study.md (resource/book recommendations per phase) with the helping-dev skill
**Answer/Decision:** Keep them separate: `helping-dev` skill defines HOW Kiro teaches (the RESEARCH → DISCUSS → ATTEMPT → REVIEW → ITERATE ritual, code review format, stuck mode). The study plan moves to `.kiro/steering/study-plan.md` as an always-included steering file that defines WHAT to recommend (trigger-based resource mapping tied to project phases). Skill = behavior, steering = knowledge. This way, changing resources doesn't require editing the skill, and changing teaching style doesn't require touching the resource list.

---


### Concept tracking: skill reads, hook writes
**Date:** 2026-07-07
**Context:** Deciding how to make the AI aware of previously-explained concepts during development
**Answer/Decision:** The agentStop hook already handles WRITING to docs/learning/ (logging concepts after they're discussed). The missing piece is READING — making the AI check if a concept was already explained before re-explaining it. The right place for that instruction is the `helping-dev` skill (RESEARCH step), not a new hook or steering file. Pattern: skill says "check docs/learning/ before explaining", hook says "log to docs/learning/ after explaining". Together they create a living dictionary that grows with the project.

---


### Learning model: Study → Build → Reflect (constructivist approach)
**Date:** 2026-07-07
**Context:** Deciding how to integrate book reading (Cosmic Python + ESM) with the development tasks
**Answer/Decision:** Each implementation task should have a prerequisite reading mapped to it. The flow is: PREP (read chapter) → CONNECT (Kiro maps concept to task) → ATTEMPT (developer implements) → REVIEW (code review + concept check) → LOG (concept recorded). This is implemented via the study-plan steering (task→reading map) + the skill's concept checkpoint. No hooks needed — this is a judgment call that belongs in conversational guidance. The reading is suggested, not gated — sometimes trying first then reading works better.

---


### Understanding before executing: diagrams first, then code
**Date:** 2026-07-07
**Context:** After generating the full spec (requirements, design, tasks), reconsidering the approach to implementation
**Answer/Decision:** Instead of mechanically following the task list, step back and understand the system's shape first through diagrams: (1) Data model / ER diagram — understand WHY the tables exist and how they relate, (2) Pipeline flow — the journey of audio from recording to indexed knowledge, (3) User flow — what happens from the player's perspective. This maps to ESM Cap. 4 (Modelos). The task list remains as reference for "what to build" but execution order is driven by understanding, not dependency graphs. The spec guides, it doesn't dictate.

---

