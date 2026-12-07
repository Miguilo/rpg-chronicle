# Implementation Plan: Phase 0.1 Foundation

## Overview

This plan implements the Phase 0 completion (frontend auth + seed script) and Phase 1 foundation (typed config, async client, repository, improved services, ARQ worker, RAG chat, migration, CI). Tasks are ordered by dependency: config → async client → repository → services → worker → endpoints → frontend → infrastructure.

## Tasks

- [ ] 1. Typed configuration with Pydantic Settings
  - [ ] 1.1 Create `chronicle/config.py` with Pydantic Settings class
    - Add `pydantic-settings` dependency via `uv add pydantic-settings`
    - Define `Settings(BaseSettings)` with fields: `next_public_supabase_url` (required, validated `https://`), `supabase_service_key` (required), `openai_api_key` (required), `anthropic_api_key` (optional), `redis_url` (optional, validated `redis://` or `rediss://`)
    - Add `@field_validator` for URL scheme checks
    - Add `@lru_cache` singleton `get_settings()` function
    - Reject empty strings for required fields
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5_

  - [ ]* 1.2 Write property tests for Settings validation (Property 1 & 2)
    - **Property 1: Settings required field validation** — For any required field missing or empty, Settings SHALL raise ValidationError naming the field
    - **Property 2: Settings URL scheme validation** — For any invalid URL scheme, Settings SHALL reject with validation error
    - Use Hypothesis `@given` with `st.text()` strategies for URL values
    - **Validates: Requirements 4.2, 4.3, 4.4**

  - [ ] 1.3 Refactor existing clients to use Settings
    - Update `chronicle/clients/openai_client.py` to import and use `get_settings()` instead of `os.environ.get`
    - Update `chronicle/clients/supabase_client.py` to import and use `get_settings()` instead of `os.environ.get`
    - Remove `dotenv` imports from client modules
    - _Requirements: 4.6_

- [ ] 2. Async Supabase client singleton
  - [ ] 2.1 Rewrite `chronicle/clients/supabase_client.py` to async
    - Replace sync `Client` with `AsyncClient` from `supabase`
    - Use `acreate_client` for initialization
    - Implement module-level singleton pattern (`_client: AsyncClient | None = None`)
    - Create `get_async_supabase_client()` async function that lazily initializes
    - Read URL and key from `get_settings()`
    - Keep the old sync `get_supabase_client()` temporarily for backward compat (remove after endpoint refactor)
    - _Requirements: 5.1, 5.2, 5.3, 5.5_

  - [ ] 2.2 Refactor `/ingest` endpoint to use async client
    - Convert `ingest()` to `async def`
    - Replace sync Supabase calls with async client
    - Await all Supabase operations
    - _Requirements: 5.4_

- [ ] 3. Checkpoint - Settings and async client
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 4. Repository layer
  - [ ] 4.1 Create `chronicle/repository.py` with typed async functions
    - Define `RepositoryError` custom exception with `table`, `operation`, and `cause` fields
    - Implement `insert_session_chunks(client, chunks)` — accepts list of Pydantic models, wraps errors
    - Implement `get_sessions_by_campaign(client, campaign_id)` — returns `list[Session]`
    - Implement `get_campaigns_by_user(client, discord_user_id)` — returns `list[Campaign]`
    - Implement `insert_entities(client, entities)` — for entity extractor results
    - Implement `insert_entity_relations(client, relations)` — for entity relations
    - Implement `vector_search_chunks(client, embedding, campaign_id, limit, threshold)` — for RAG
    - Implement `save_chat_query(client, query)` — for chat history
    - All functions accept `AsyncClient` as first parameter (DI)
    - All query functions return Pydantic models, empty list for zero matches
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5_

  - [ ] 4.2 Add Pydantic models for repository input/output
    - Add to `chronicle/models.py`: `Campaign`, `Session`, `SessionChunk`, `Entity`, `EntityRelation`, `SessionChunkCreate`, `EntityCreate`, `EntityRelationCreate`, `ChatQueryCreate`
    - Use proper type annotations with `UUID`, `datetime`, `Literal` types
    - _Requirements: 6.4_

  - [ ]* 4.3 Write property tests for repository error wrapping (Property 3)
    - **Property 3: Repository error wrapping** — For any exception raised by the Supabase client, the repository SHALL raise RepositoryError containing table name, operation type, and original error message
    - Mock the Supabase client to raise various exceptions
    - Verify RepositoryError always contains the expected context
    - **Validates: Requirements 6.3**

  - [ ] 4.4 Refactor `/ingest` endpoint to use repository
    - Replace direct `supabase_client.table(...).insert(...)` with `repository.insert_session_chunks()`
    - Pass async client from `get_async_supabase_client()`
    - _Requirements: 6.1_

- [ ] 5. Improved chunker with sentence boundaries
  - [ ] 5.1 Rewrite `chronicle/services/chunker.py` with sentence-boundary splitting
    - Implement sentence detection (split on `.` `!` `?` followed by whitespace or end-of-string)
    - Group sentences into chunks up to `chunk_size` (default 1000)
    - Implement overlap as complete trailing sentences up to `overlap` chars (default 200)
    - Handle edge cases: empty text returns `[]`, single long sentence allowed to exceed limit
    - Validate overlap < chunk_size, raise ValueError otherwise
    - Return list of dicts with `content` and `chunk_index` keys (preserving existing interface)
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5, 7.6, 7.7_

  - [ ]* 5.2 Write property tests for chunker (Properties 4, 5, 6, 7)
    - **Property 4: Sentence boundary splitting** — No chunk starts or ends mid-sentence
    - **Property 5: Size invariant** — Every chunk ≤ chunk_size unless it's a single oversized sentence
    - **Property 6: Overlap integrity** — Overlap between consecutive chunks consists of complete sentences
    - **Property 7: Round-trip** — Concatenating non-overlapping portions reproduces the original text
    - Use Hypothesis `st.text()` with sentence-like generators
    - **Validates: Requirements 7.1, 7.2, 7.3, 7.6**

- [ ] 6. Checkpoint - Repository and chunker
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 7. Transcriber service
  - [ ] 7.1 Create `chronicle/services/transcriber.py`
    - Implement `async def transcribe(file_path: str, language: str | None = None) -> str`
    - Validate file exists (raise `FileNotFoundError`)
    - Validate file extension is in `{mp3, mp4, m4a, wav, webm}` (raise `ValueError`)
    - Validate file size ≤ 25 MB (raise `ValueError`)
    - Call OpenAI Whisper API with the audio file
    - Pass optional `language` parameter to Whisper
    - Wrap API errors with status code and message
    - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.5, 8.6, 8.7_

  - [ ]* 7.2 Write property test for transcriber format validation (Property 8)
    - **Property 8: Transcriber format validation** — For any file path with unsupported extension, raise ValueError listing accepted formats without making API calls
    - Use Hypothesis to generate random file extensions not in the allowed set
    - **Validates: Requirements 8.6**

- [ ] 8. Entity extractor service
  - [ ] 8.1 Create `chronicle/services/extractor.py`
    - Add `anthropic` dependency via `uv add anthropic`
    - Define `ExtractedEntity` and `ExtractedRelation` dataclasses
    - Implement `async def extract_entities(text, campaign_name, known_entities)` → `tuple[list[ExtractedEntity], list[ExtractedRelation]]`
    - Validate input length ≤ 4000 chars (raise `ValueError`)
    - Build structured prompt requesting JSON output with entity types constrained to allowed values
    - Include campaign context and known entities in prompt
    - Call Claude Haiku, parse JSON response
    - Retry once on malformed JSON, raise with raw response on second failure
    - Return empty lists when no entities found
    - _Requirements: 9.1, 9.2, 9.3, 9.4, 9.5, 9.6, 9.7, 9.8_

  - [ ]* 8.2 Write property tests for entity extractor (Properties 9 & 10)
    - **Property 9: Entity type constraint** — Every returned entity type is one of the allowed values
    - **Property 10: Input length validation** — Text > 4000 chars raises validation error before any API call
    - Mock the Anthropic client for Property 9 tests
    - Use Hypothesis `st.text(min_size=4001)` for Property 10
    - **Validates: Requirements 9.2, 9.6, 9.8**

- [ ] 9. Audio service
  - [ ] 9.1 Create `chronicle/services/audio.py`
    - Implement `async def download_audio(url: str, dest_dir: str) -> str` using `httpx`
    - Implement `async def merge_tracks(file_paths: list[str], output_path: str) -> str` using `asyncio.subprocess` with ffmpeg
    - Validate non-empty file list (raise `ValueError`)
    - Check ffmpeg availability before merge
    - Handle HTTP errors (4xx/5xx) with URL and status code
    - Handle network errors (DNS, timeout, connection refused) with URL and description
    - Clean up individual tracks after successful merge
    - Clean up all downloaded files on merge failure
    - _Requirements: 10.1, 10.2, 10.3, 10.4, 10.5, 10.6, 10.7, 10.8_

- [ ] 10. ARQ worker and job endpoints
  - [ ] 10.1 Create `chronicle/worker.py` with ARQ worker
    - Add `arq` dependency via `uv add arq`
    - Implement `async def process_session_job(ctx, session_id)` with full pipeline: download → transcribe → chunk → embed → extract → save
    - Update session status to "processing" at start, "ready" on success
    - On failure: set status to "error", store which step failed in `error_message`
    - Define `WorkerSettings` class with `functions` list and `redis_settings` from Settings
    - _Requirements: 11.1, 11.4, 11.5, 11.6, 11.9_

  - [ ] 10.2 Add job API endpoints to `chronicle/api.py`
    - Add `POST /jobs/process-session` — validate session exists, enqueue job, return `job_id`
    - Add `GET /jobs/{job_id}/status` — return job status (queued/running/completed/failed)
    - Return 404 for non-existent session_id or job_id
    - Add request/response models: `ProcessSessionRequest`, `ProcessSessionResponse`, `JobStatusResponse`
    - _Requirements: 11.2, 11.3, 11.7, 11.8_

- [ ] 11. Checkpoint - Services and worker
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 12. Database migration 002
  - [ ] 12.1 Create `supabase/migrations/002_entities_relations.sql`
    - Create `entities` table with all columns, constraints, and CHECK on type
    - Create `entity_relations` table with columns, FK constraints, confidence CHECK (0.0-1.0)
    - Create `chat_queries` table with all columns
    - Create indexes on `entities(campaign_id, type)` and `entity_relations(campaign_id, source_id, target_id)`
    - Create rollback file `supabase/migrations/002_entities_relations_rollback.sql` that drops tables in reverse order
    - _Requirements: 12.1, 12.2, 12.3, 12.4, 12.5_

- [ ] 13. RAG chat endpoint
  - [ ] 13.1 Create `chronicle/services/rag.py`
    - Implement `async def answer_query(query, campaign_id, user_discord_id) -> ChatResponse`
    - Validate query length (1-1000 chars), raise `ValueError` for violations
    - Validate campaign exists (raise error for non-existent campaign_id)
    - Embed query using embedder service
    - Call `repository.vector_search_chunks()` with threshold 0.7
    - If no chunks above threshold: return "insufficient information" response without LLM call
    - If chunks found: build context + call LLM for answer
    - Save query/response/sources/latency to `chat_queries` via repository
    - Return `ChatResponse` with answer and sources
    - _Requirements: 13.1, 13.2, 13.3, 13.4, 13.5, 13.6, 13.7, 13.8_

  - [ ] 13.2 Add `POST /chat` endpoint to `chronicle/api.py`
    - Wire up `ChatRequest` → `answer_query()` → `ChatResponse`
    - Handle domain errors and map to appropriate HTTP status codes
    - Return 503 for external service failures (no internal details leaked)
    - _Requirements: 13.6, 13.7_

  - [ ]* 13.3 Write property test for chat query length validation (Property 11)
    - **Property 11: Chat query length validation** — For any query that is empty or > 1000 chars, return validation error
    - Use Hypothesis to generate strings of length 0 and length > 1000
    - **Validates: Requirements 13.6**

- [ ] 14. Checkpoint - Migration and RAG chat
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 15. Seed data script
  - [ ] 15.1 Create `supabase/seed.py`
    - Use fixed UUIDs for all records (idempotent upserts)
    - Insert: 1 campaign, 2 campaign_members (1 gm, 1 player), 2 sessions (1 "ready", 1 "processing"), 2+ session_chunks per ready session with valid 1536-dim embeddings
    - Use Supabase service key from env (bypass RLS)
    - Exit non-zero on failure with table/operation error message
    - Run with `uv run python supabase/seed.py`
    - _Requirements: 3.1, 3.2, 3.3, 3.4_

- [ ] 16. Frontend: Discord OAuth login and dashboard
  - [ ] 16.1 Set up Supabase SSR client for Next.js
    - Install `@supabase/ssr` and `@supabase/supabase-js` packages
    - Create `lib/supabase/server.ts` (server-side client)
    - Create `lib/supabase/client.ts` (browser client)
    - _Requirements: 1.1_

  - [ ] 16.2 Create login page with Discord OAuth
    - Create `app/login/page.tsx` with "Sign in with Discord" button
    - Implement OAuth flow using Supabase Auth `signInWithOAuth({ provider: 'discord' })`
    - Display error message on OAuth failure with retry option
    - Handle OAuth callback redirect
    - _Requirements: 1.1, 1.2, 1.3_

  - [ ] 16.3 Create auth middleware
    - Create `middleware.ts` to guard all routes except `/login`
    - Redirect unauthenticated users to `/login`
    - Implement sign-out functionality
    - _Requirements: 1.4, 1.5_

  - [ ] 16.4 Create dashboard with campaign and session list
    - Create `app/dashboard/page.tsx` — Server Component listing user's campaigns
    - Create `app/dashboard/[campaignId]/page.tsx` — sessions for selected campaign, ordered by session_number desc, max 50
    - Display session title, number, status, and formatted date
    - Handle empty states (no campaigns, no sessions)
    - Handle fetch errors with retry option
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6_

- [ ] 17. Checkpoint - Frontend and seed
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 18. CI pipeline and git workflow
  - [ ] 18.1 Create `.github/workflows/ci.yml`
    - Backend job: Python 3.11+, `uv sync`, `ruff check`, `pytest`
    - Frontend job: Node.js 20+, `pnpm install`, `eslint`, `tsc --noEmit`
    - Trigger on push to any branch and PR open/sync
    - Cache `uv` and `pnpm store`
    - Both jobs must pass for green status
    - _Requirements: 14.1, 14.2, 14.3, 14.4, 14.5, 14.6_

  - [ ] 18.2 Create `CONTRIBUTING.md` with git workflow documentation
    - Document branch protection setup steps
    - List required status checks
    - Document approval policy (self-approval OK for solo dev)
    - Include instructions for reproducing branch protection via GitHub settings
    - _Requirements: 15.1, 15.2, 15.3, 15.4_

- [ ] 19. Final checkpoint
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation
- Property tests validate universal correctness properties from the design document
- Unit tests validate specific examples and edge cases
- Dependency order: Settings (1) → Async Client (2) → Repository (4) → Services (5, 7, 8, 9) → Worker (10) → RAG (13) → Frontend (16)
- The frontend (task 16) and backend services (tasks 7-13) can be developed in parallel after the repository layer is done
- Migration 002 (task 12) should be applied before testing the entity extractor and RAG chat with real data

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1"] },
    { "id": 1, "tasks": ["1.2", "1.3"] },
    { "id": 2, "tasks": ["2.1"] },
    { "id": 3, "tasks": ["2.2", "4.2"] },
    { "id": 4, "tasks": ["4.1"] },
    { "id": 5, "tasks": ["4.3", "4.4", "5.1"] },
    { "id": 6, "tasks": ["5.2", "7.1", "8.1", "9.1", "12.1"] },
    { "id": 7, "tasks": ["7.2", "8.2", "10.1", "15.1", "16.1"] },
    { "id": 8, "tasks": ["10.2", "13.1", "16.2", "16.3"] },
    { "id": 9, "tasks": ["13.2", "13.3", "16.4"] },
    { "id": 10, "tasks": ["18.1", "18.2"] }
  ]
}
```
