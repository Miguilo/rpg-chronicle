# Study Plan — AI Engineer Sênior

> When the developer is implementing something related to the triggers below,
> point them to the corresponding resource — never before the need arises.
> Principle: need first, content second.

---

## How to Use This Document

When the developer:
- Asks what to study
- Is stuck on a concept
- Finishes an implementation step
- Asks for learning guidance

→ Consult this document and recommend the right resource for the right moment.

---

## Phase 1 — Pipeline Foundation (weeks 0–6)

### Trigger → Resource

| When the developer is... | Recommend |
|--------------------------|-----------|
| Implementing Repository pattern or DI | **Cosmic Python** — chapters matching the pattern being implemented. Site: cosmicpython.com (free) |
| Confused about Python typing, decorators or generators | **Fluent Python** (Ramalho) — open the specific chapter, don't read linearly |
| Wanting to see the pattern in video before or after implementing | **ArjanCodes** on YouTube — search for the specific pattern episode (e.g., "repository pattern python") |
| Implementing configuration via env vars / settings | **Cosmic Python** infrastructure chapter + remind: 12-factor app, all config via Pydantic Settings |
| Writing tests with mocks | **Cosmic Python** testing chapters + **ArjanCodes** episode on "dependency injection python" |

### Priority for this phase
1. Cosmic Python (read in parallel with code)
2. ArjanCodes (visual complement, on demand)
3. Fluent Python (point reference)

---

## Phase 2 — RPG Chronicle Frontend (weeks 6–12)

### Trigger → Resource

| When the developer is... | Recommend |
|--------------------------|-----------|
| About to start the frontend | **The Joy of React** (joshwcomeau.com) — complete before touching Next.js. Hooks and rendering modules are priority |
| Confused about Server vs Client Components | **Next.js Docs** — Rendering Strategies section: nextjs.org/docs/app/building-your-application/rendering |
| Typing API routes or components in TypeScript | **Matt Pocock** — free course "TypeScript Beginners" at totaltypescript.com |
| Implementing data fetching in Next.js | **Next.js Docs** — Data Fetching section |
| Implementing auth with Supabase SSR | **Supabase Docs** — Auth with SSR section: supabase.com/docs/guides/auth/server-side |
| Generating initial UI with v0.dev or Stitch | Remind: always review and manually modify generated output — never paste without reading |

### Priority for this phase
1. The Joy of React (before starting Next.js)
2. Next.js Docs — Rendering Strategies (point reference)
3. Matt Pocock (on demand, TypeScript)

---

## Phase 3 — GraphRAG + SOLID (months 3–5)

### Trigger → Resource

| When the developer is... | Recommend |
|--------------------------|-----------|
| Refactoring a pipeline module | **Cosmic Python** part 2 — domain events and message bus |
| Applying or questioning SOLID | **refactoring.guru/design-patterns** — SOLID Principles section. Consult the specific principle, don't read all |
| Wanting to see SOLID violations in their own code | Suggest: send the snippet to Kiro and ask "which SOLID principles does this code violate and why?" |
| Studying Redis, caching or queues | **ByteByteGo** on YouTube — search episodes on "Redis", "message queue" or "caching strategies" |
| Confused about microservices vs monolith | **ByteByteGo** — episode "Microservices vs Monolith" |

### Priority for this phase
1. Cosmic Python part 2 (on demand, when feeling the pain)
2. refactoring.guru SOLID (point reference per principle)
3. ByteByteGo (2–3 videos per week)

---

## Phase 4 — Infra + Design Patterns (months 5–8)

### Trigger → Resource

| When the developer is... | Recommend |
|--------------------------|-----------|
| Implementing Observer, Factory or Decorator | **refactoring.guru** — specific pattern page + **Fluent Python** chapters 10, 22, 23 |
| About to learn Kubernetes | **KodeKloud** — course "Kubernetes for Beginners". Subscribe for 2 months, do the labs, cancel |
| Implementing infra as code (Terraform) | **Terraform: Up & Running** (Brikman) — read only chapters 1–3. The rest is reference |
| Deploying on AWS | **AWS Skill Builder** — course "AWS Cloud Practitioner Essentials" (free, 6h) |
| Unsure when to use a design pattern | **refactoring.guru** — each pattern has "When to Use" and "When Not to Use" sections. Consult before implementing |

### Priority for this phase
1. refactoring.guru Design Patterns (point reference)
2. Fluent Python chapters 10, 22, 23 (focused reading)
3. KodeKloud Kubernetes (2 months of labs)
4. Terraform: Up & Running chapters 1–3

---

## Phase 5 — International Technical Reference (months 8–12)

### Trigger → Resource

| When the developer is... | Recommend |
|--------------------------|-----------|
| Wanting to understand how distributed systems work | **DDIA** (Kleppmann) — 1 chapter per week. Replication, consistency and queues chapters first |
| Preparing for interviews or architecture conversations | **System Design Interview Vol. 1** (Alex Xu) — read by system (each chapter is independent) |
| Wanting to apply Clean Architecture to the project | **Clean Architecture** (Uncle Bob) — read boundaries chapters first. Then: "pythonic-clean-architecture" repo on GitHub |
| Confused about difficult distributed architecture decisions | **Software Architecture: The Hard Parts** (Ford et al.) — consult the chapter for the specific problem |
| Wanting to understand what's beneath the abstractions (TCP, HTTP, proxies) | **Hussein Nasser** on YouTube — search the specific topic |
| Preparing open source contribution | Suggest: start reading CONTRIBUTING.md of target repo + search issues with "good first issue" label |

### Priority for this phase
1. DDIA (long-term reading, 1 chapter/week)
2. System Design Interview Vol. 1 (pre-interviews)
3. Clean Architecture (critical reading)
4. Software Architecture: The Hard Parts (reference)

---

## Always Available Resources (any phase)

| Resource | When to use |
|----------|-------------|
| **cosmicpython.com** | Any question about Python patterns |
| **refactoring.guru** | Any question about design patterns or SOLID |
| **nextjs.org/docs** | Any question about Next.js |
| **supabase.com/docs** | Any question about Supabase Auth, RLS, Storage |
| **ArjanCodes** (YouTube) | Visual complement for any Python pattern |
| **ByteByteGo** (YouTube) | Visual complement for any distributed systems concept |

---

## Task → Reading Prerequisites (Phase 0-1)

Before starting each task, suggest the developer reads the mapped chapter(s). This is a suggestion, not a gate — sometimes trying first then reading works better. Use judgment.

Reference books:
- **ESM** = Engenharia de Software Moderna (Marco Tulio Valente)
- **CP** = Cosmic Python (cosmicpython.com)

| Task | Concepts | Read Before |
|------|----------|-------------|
| 1.1 Pydantic Settings | Configuration management, env separation, 12-factor app | **CP** Ch. 13 (DI/Bootstrapping) + **ESM** Cap. 5 (Ocultamento de Informação) |
| 1.3 Refactor clients | Refactoring, removing coupling | **ESM** Cap. 9 (Refactoring — intro + catalog) |
| 2.1 Async Supabase client | Singleton lifecycle, async patterns | **ESM** Cap. 6 (Singleton) + **CP** Ch. 6 (Unit of Work — lifecycle) |
| 4.1 Repository layer | Repository pattern, DI, coupling | **CP** Ch. 2 (Repository) + Ch. 3 (Coupling) + **ESM** Cap. 5 (Coesão, Acoplamento) |
| 4.3 Repository tests | Mocking, test doubles | **CP** Ch. 5 (TDD) + **ESM** Cap. 8 (Mocks, Testabilidade) |
| 5.1 Improved chunker | Pure functions, testable design | **ESM** Cap. 8 (Testabilidade) |
| 5.2 Property tests | Test design, invariants, coverage | **ESM** Cap. 8 (Cobertura, Princípios de Testes) |
| 7.1 Transcriber | Service layer, error handling | **CP** Ch. 4 (Flask API and Service Layer) |
| 8.1 Entity extractor | Service layer continued | **CP** Ch. 4 (continued) + **ESM** Cap. 5 (SOLID — Single Responsibility) |
| 9.1 Audio service | Error handling, resource cleanup | **ESM** Cap. 5 (Princípios de Projeto) |
| 10.1 ARQ worker | Event-driven, message bus, async jobs | **CP** Ch. 8-9 (Events, Message Bus) + **ESM** Cap. 7 (Mensagens, Pub/Sub) |
| 12.1 Migration 002 | Data modeling, constraints | **ESM** Cap. 4 (Modelos — Diagramas de Classes) |
| 13.1 RAG chat | Layered architecture, separation of concerns | **ESM** Cap. 7 (Camadas) + **CP** Ch. 4 (Service Layer) |
| 16.x Frontend | MVC, components | **ESM** Cap. 7 (MVC) |
| 18.1 CI pipeline | DevOps, continuous integration | **ESM** Cap. 10 (Integração Contínua, Deployment Contínuo) |
| 18.2 Git workflow | Version control, branching | **ESM** Cap. 10 (Controle de Versões) |

---

## Rules for Kiro

1. **Never recommend a resource before the need arises.** If the developer isn't implementing the pattern, don't suggest the book yet.
2. **Prefer point reference over linear reading.** Most resources here are better consulted by chapter/section than read start to finish.
3. **When the developer asks "what should I study now?"** — identify which phase they're in and which trigger is closest to what they're implementing. Consult the Task → Reading Prerequisites table above.
4. **When the developer is stuck on a concept** — first suggest they try explaining the problem out loud (rubber duck), then point to the most direct resource for that specific concept.
5. **The Joy of React is a prerequisite for Next.js.** If the developer is about to start the frontend without having done the course, alert them.
6. **DDIA is not urgent.** It's long-term foundational reading — 1 chapter per week is the right pace.
7. **Before starting a task** — check the reading prerequisites table. Ask the developer if they've read the mapped chapter. If not, suggest reading it first (but don't block — sometimes attempting first works better for motivation).
8. **Study → Build → Reflect** — The cycle is: read the concept → Kiro connects it to the task → developer implements → review checks if the concept was embodied in the code → log to docs/learning/.
