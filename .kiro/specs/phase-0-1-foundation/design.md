# Design Document

## Overview

This design covers completing Phase 0 (Discord OAuth frontend + seed script) and building Phase 1 (Solid Foundation) of RPG Chronicle. The system evolves from a single synchronous ingest endpoint into an organized, testable backend with async patterns, a background job queue, and multiple pipeline services.

**Key outcomes:**
- Frontend: Next.js app with Discord login via Supabase Auth and a campaign/session list dashboard
- Backend: Typed config (Pydantic Settings), async Supabase client, repository layer, improved chunker, transcriber, entity extractor, audio service, ARQ job queue, and RAG chat endpoint
- Infrastructure: Migration 002 (entities/relations tables), GitHub Actions CI, and branch protection on main

**Design principles (per project philosophy):**
- MVP first — keep implementations simple, no premature abstractions
- No classes/factories for 10-line functions — plain functions with clear signatures
- Dependency injection via parameters for testability
- Async-first on the backend (FastAPI is async-native)

## Architecture

```mermaid
graph TD
    subgraph Frontend ["apps/web (Next.js 15)"]
        LP[Login Page]
        DASH[Dashboard]
        LP -->|Supabase Auth| DASH
    end

    subgraph Backend ["apps/backend (FastAPI + UV)"]
        API[FastAPI Router]
        SETTINGS[Pydantic Settings]
        REPO[Repository Layer]
        CHUNKER[Chunker Service]
        EMBEDDER[Embedder Service]
        TRANSCRIBER[Transcriber Service]
        EXTRACTOR[Entity Extractor]
        AUDIO[Audio Service]
        RAG[RAG Chat]
        ARQ[ARQ Worker]
    end

    subgraph Infrastructure
        SB[(Supabase PostgreSQL + pgvector)]
        REDIS[(Redis)]
        OPENAI[OpenAI API]
        ANTHROPIC[Anthropic API]
    end

    DASH -->|Supabase Client SSR| SB
    API --> REPO
    REPO --> SB
    API -->|POST /jobs/process-session| ARQ
    ARQ --> AUDIO
    ARQ --> TRANSCRIBER
    ARQ --> CHUNKER
    ARQ --> EMBEDDER
    ARQ --> EXTRACTOR
    ARQ --> REPO
    ARQ --> REDIS
    RAG --> EMBEDDER
    RAG --> REPO
    RAG --> OPENAI
    TRANSCRIBER --> OPENAI
    EXTRACTOR --> ANTHROPIC
    SETTINGS -.->|config| API
    SETTINGS -.->|config| ARQ
```

### Component Interaction Flow

**Ingest (Phase 0 — existing, to be refactored):**
```
POST /ingest → chunk_text() → generate_embeddings() → repository.insert_chunks()
```

**Full Pipeline (Phase 1 — new, async via ARQ):**
```
POST /jobs/process-session → enqueue job → ARQ picks up →
  audio_service.download() → audio_service.merge() →
  transcriber.transcribe() → chunker.chunk_text() →
  embedder.generate_embeddings() → extractor.extract() →
  repository.save_all() → update session status
```

**RAG Chat (Phase 1):**
```
POST /chat → embedder.embed_query() → repository.vector_search() →
  LLM generate answer → repository.save_chat_query() → response
```

## Components and Interfaces

### Frontend (Next.js 15 App Router)

| Component | Responsibility |
|-----------|---------------|
| `app/login/page.tsx` | Discord OAuth button, error display, redirect handling |
| `app/dashboard/page.tsx` | Campaign list (Server Component), campaign selection |
| `app/dashboard/[campaignId]/page.tsx` | Session list for selected campaign |
| `lib/supabase/server.ts` | Supabase SSR client (server-side) |
| `lib/supabase/client.ts` | Supabase browser client |
| `middleware.ts` | Auth guard — redirect unauthenticated users to login |

**Auth flow:** Uses `@supabase/ssr` package for server-side session management. Discord OAuth is configured entirely in the Supabase dashboard — no custom OAuth logic needed.

### Backend Services

#### Settings (`chronicle/config.py`)

```python
from pydantic_settings import BaseSettings
from functools import lru_cache

class Settings(BaseSettings):
    next_public_supabase_url: str      # required, validated https://
    supabase_service_key: str          # required
    openai_api_key: str                # required
    anthropic_api_key: str | None = None  # optional
    redis_url: str | None = None         # optional, validated redis:// or rediss://

    model_config = {"env_file": ".env"}

@lru_cache(maxsize=1)
def get_settings() -> Settings:
    return Settings()
```

#### Async Supabase Client (`chronicle/clients/supabase_client.py`)

```python
from supabase import AsyncClient, acreate_client

_client: AsyncClient | None = None

async def get_async_supabase_client() -> AsyncClient:
    global _client
    if _client is None:
        settings = get_settings()
        _client = await acreate_client(
            settings.next_public_supabase_url,
            settings.supabase_service_key,
        )
    return _client
```

#### Repository (`chronicle/repository.py`)

Plain async functions that accept the Supabase client as a parameter:

```python
async def insert_session_chunks(client: AsyncClient, chunks: list[SessionChunkCreate]) -> None: ...
async def get_sessions_by_campaign(client: AsyncClient, campaign_id: UUID) -> list[Session]: ...
async def get_campaigns_by_user(client: AsyncClient, discord_user_id: str) -> list[Campaign]: ...
async def insert_entities(client: AsyncClient, entities: list[EntityCreate]) -> None: ...
async def insert_entity_relations(client: AsyncClient, relations: list[EntityRelationCreate]) -> None: ...
async def vector_search_chunks(client: AsyncClient, embedding: list[float], campaign_id: UUID, limit: int = 5, threshold: float = 0.7) -> list[SessionChunk]: ...
async def save_chat_query(client: AsyncClient, query: ChatQueryCreate) -> None: ...
```

#### Chunker (`chronicle/services/chunker.py`)

Refactored to split at sentence boundaries with configurable chunk size and overlap:

```python
def chunk_text(text: str, chunk_size: int = 1000, overlap: int = 200) -> list[dict]:
    """Split text into chunks at sentence boundaries with overlap."""
    ...
```

#### Transcriber (`chronicle/services/transcriber.py`)

```python
async def transcribe(file_path: str, language: str | None = None) -> str:
    """Transcribe audio file using Whisper API. Returns plain text."""
    ...
```

#### Entity Extractor (`chronicle/services/extractor.py`)

```python
@dataclass
class ExtractedEntity:
    name: str
    type: str  # character|location|faction|item|event|secret|concept
    description: str

@dataclass
class ExtractedRelation:
    source_name: str
    relation_type: str
    target_name: str
    description: str

async def extract_entities(
    text: str,
    campaign_name: str,
    known_entities: list[dict],
) -> tuple[list[ExtractedEntity], list[ExtractedRelation]]:
    ...
```

#### Audio Service (`chronicle/services/audio.py`)

```python
async def download_audio(url: str, dest_dir: str) -> str:
    """Download audio file from URL. Returns local path."""
    ...

async def merge_tracks(file_paths: list[str], output_path: str) -> str:
    """Merge multiple audio tracks into a single WAV using ffmpeg."""
    ...
```

#### ARQ Worker (`chronicle/worker.py`)

```python
async def process_session_job(ctx: dict, session_id: str) -> None:
    """Full pipeline: download → transcribe → chunk → embed → extract → save."""
    ...

class WorkerSettings:
    functions = [process_session_job]
    redis_settings = RedisSettings.from_dsn(get_settings().redis_url)
```

#### RAG Chat (`chronicle/services/rag.py`)

```python
async def answer_query(
    query: str,
    campaign_id: UUID,
    user_discord_id: str,
) -> ChatResponse:
    """Embed query → vector search → LLM answer → save to chat_queries."""
    ...
```

### API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/ingest` | (existing, refactored to async) Chunk + embed + save |
| POST | `/jobs/process-session` | Enqueue full pipeline job |
| GET | `/jobs/{job_id}/status` | Check job status |
| POST | `/chat` | RAG chat query |
| GET | `/health` | Health check |

### Seed Script (`supabase/seed.py`)

A standalone Python script (run with `uv run python supabase/seed.py`) that uses the Supabase service key to insert sample data. Uses fixed UUIDs and upsert logic for idempotency.

### CI Pipeline (`.github/workflows/ci.yml`)

Two parallel jobs:
1. **backend**: `uv sync` → `ruff check` → `pyright` → `pytest`
2. **frontend**: `pnpm install` → `eslint` → `tsc --noEmit`

Both use dependency caching (uv cache, pnpm store).

## Data Models

### Backend Pydantic Models

```python
# Request/Response models
class IngestRequest(BaseModel):
    transcription: str
    session_id: UUID
    campaign_id: UUID
    session_title: str | None = None

class IngestResponse(BaseModel):
    chunk_count: int
    success: bool

class ProcessSessionRequest(BaseModel):
    session_id: UUID

class ProcessSessionResponse(BaseModel):
    job_id: str

class JobStatusResponse(BaseModel):
    job_id: str
    status: Literal["queued", "running", "completed", "failed"]

class ChatRequest(BaseModel):
    query: str  # 1-1000 characters
    campaign_id: UUID
    user_discord_id: str

class ChatResponse(BaseModel):
    answer: str
    sources: list[ChunkSource]

class ChunkSource(BaseModel):
    session_id: UUID
    chunk_index: int

# DB row models (returned by repository)
class Campaign(BaseModel):
    id: UUID
    discord_server_id: str
    name: str
    created_at: datetime

class Session(BaseModel):
    id: UUID
    campaign_id: UUID
    session_number: int
    title: str | None
    status: Literal["recording", "processing", "indexing", "ready", "error"]
    recorded_at: datetime | None
    duration_seconds: int | None

class SessionChunk(BaseModel):
    id: UUID
    session_id: UUID
    campaign_id: UUID
    content: str
    chunk_index: int
    speaker: str | None

class Entity(BaseModel):
    id: UUID
    campaign_id: UUID
    name: str
    type: Literal["character", "location", "faction", "item", "event", "secret", "concept"]
    description: str | None

class EntityRelation(BaseModel):
    id: UUID
    source_id: UUID
    target_id: UUID
    relation_type: str
    description: str | None
    confidence: float
```

### Database (Migration 002)

As specified in the steering document and requirements — creates `entities`, `entity_relations`, and `chat_queries` tables with proper foreign keys, constraints, and indexes. Includes rollback SQL for reversibility.

### Frontend Data Flow

The frontend reads data directly from Supabase using the `@supabase/ssr` client with the user's auth token. No backend API calls needed for reading campaigns/sessions (Supabase handles query + RLS).

- **Server Components** make Supabase queries server-side (no client JS needed)
- **Auth state** managed by Supabase's `@supabase/ssr` helpers in middleware



## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Settings required field validation

*For any* required configuration field (NEXT_PUBLIC_SUPABASE_URL, SUPABASE_SERVICE_KEY, OPENAI_API_KEY), when that field is missing or set to an empty string in the environment, instantiating Settings SHALL raise a ValidationError that names the missing field.

**Validates: Requirements 4.2, 4.3**

### Property 2: Settings URL scheme validation

*For any* string value provided for NEXT_PUBLIC_SUPABASE_URL that does not begin with "https://", Settings SHALL reject it with a validation error. *For any* non-None string value provided for REDIS_URL that does not begin with "redis://" or "rediss://", Settings SHALL reject it with a validation error.

**Validates: Requirements 4.4**

### Property 3: Repository error wrapping

*For any* repository function and *for any* exception raised by the Supabase client during execution, the repository SHALL raise a custom exception that contains the table name, the operation type (insert or query), and the original error message.

**Validates: Requirements 6.3**

### Property 4: Chunker sentence boundary splitting

*For any* non-empty text containing multiple sentences (where sentences are delimited by `.` `!` or `?` followed by whitespace or end-of-string), each chunk boundary SHALL align with a sentence boundary — no chunk shall start or end in the middle of a sentence.

**Validates: Requirements 7.1**

### Property 5: Chunker size invariant

*For any* non-empty text input, every chunk produced by the chunker SHALL have a character length less than or equal to the configured chunk_size, except when a chunk contains exactly one sentence whose length exceeds chunk_size.

**Validates: Requirements 7.2**

### Property 6: Chunker overlap integrity

*For any* text that produces two or more chunks, the overlapping region between consecutive chunks SHALL consist of complete sentences whose combined length is closest to but does not exceed the configured overlap size.

**Validates: Requirements 7.3**

### Property 7: Chunker round-trip (content preservation)

*For any* input text, concatenating the non-overlapping portions of all chunks produced by the chunker in order SHALL produce a string that is character-for-character identical to the original input text.

**Validates: Requirements 7.6**

### Property 8: Transcriber format validation

*For any* file path whose extension is not one of {mp3, mp4, m4a, wav, webm}, the transcriber SHALL raise a ValueError indicating the unsupported format and listing the accepted formats, without making any API call.

**Validates: Requirements 8.6**

### Property 9: Entity type constraint

*For any* valid text input that produces extraction results, every entity in the returned list SHALL have a type field whose value is one of: "character", "location", "faction", "item", "event", "secret", "concept".

**Validates: Requirements 9.2, 9.6**

### Property 10: Entity extractor input length validation

*For any* text input whose character length exceeds 4000, the entity extractor SHALL raise a validation error before making any external API call.

**Validates: Requirements 9.8**

### Property 11: Chat query length validation

*For any* query string that is empty or exceeds 1000 characters, the RAG chat endpoint SHALL return a validation error indicating the query length constraint.

**Validates: Requirements 13.6**

## Error Handling

### Strategy

Error handling follows a layered approach — each layer catches its own concerns and wraps errors with context before propagating:

| Layer | Error Type | Behavior |
|-------|-----------|----------|
| Settings | `ValidationError` (Pydantic) | Fails at startup with field names — app never serves requests |
| Repository | `RepositoryError(table, operation, cause)` | Wraps Supabase client exceptions with context |
| Services (transcriber, extractor, audio) | Domain exceptions | `FileNotFoundError`, `ValueError`, `TranscriptionError`, `ExtractionError` |
| ARQ Worker | Catches all service errors | Sets session status to "error", stores error_message |
| API endpoints | `HTTPException` | Translates domain errors to appropriate HTTP status codes |
| Frontend | UI error state | Shows user-friendly message, offers retry |

### Key Error Patterns

**Fail-fast configuration:** Settings validation runs at import time. If any required env var is missing, the app crashes immediately with a clear error — no silent failures at runtime.

**External service errors (OpenAI, Anthropic):** Services catch API exceptions and re-raise with context (status code, service name). The API layer maps these to 503 Service Unavailable without leaking internal details.

**ARQ pipeline errors:** The worker wraps the entire pipeline in try/except. On failure, it records which step failed (download, transcribe, chunk, embed, extract) in `session.error_message` and sets status to "error". This makes debugging straightforward — look at the session's error_message.

**Repository errors:** All Supabase client exceptions are caught and wrapped in `RepositoryError` with table name and operation. This makes error logs actionable ("insert failed on session_chunks" vs generic "database error").

**Frontend errors:** All data fetches have error boundaries. Failed fetches show an error message with a retry button. Auth errors redirect to login.

## Testing Strategy

### Unit Tests (pytest)

Focus on pure logic and isolated behavior:
- **Chunker**: sentence splitting, size limits, overlap, round-trip, edge cases (empty, long sentences)
- **Settings**: validation rules, singleton behavior
- **Repository**: return types, error wrapping (mocked Supabase client)
- **Transcriber**: format validation, size validation (no API calls needed)
- **Entity Extractor**: type validation, input length rejection, JSON parsing (mocked API)
- **RAG Chat**: query validation, threshold logic (mocked dependencies)

### Property-Based Tests (Hypothesis)

The project uses **Hypothesis** (Python PBT library) for property-based testing. Each property test references its design property and runs a minimum of 100 iterations.

Tag format: `# Feature: phase-0-1-foundation, Property N: <title>`

Properties to implement:
1. Settings required field validation (Property 1)
2. Settings URL scheme validation (Property 2)
3. Repository error wrapping (Property 3)
4. Chunker sentence boundary (Property 4)
5. Chunker size invariant (Property 5)
6. Chunker overlap integrity (Property 6)
7. Chunker round-trip (Property 7)
8. Transcriber format validation (Property 8)
9. Entity type constraint (Property 9)
10. Entity extractor input length validation (Property 10)
11. Chat query length validation (Property 11)

**Configuration**: Each property test uses `@settings(max_examples=100)` minimum.

### Integration Tests

Tested with mocked external services (no real API calls in CI):
- Ingest endpoint (end-to-end with mocked OpenAI + Supabase)
- Process session job (all pipeline steps mocked)
- RAG chat flow (mocked embedder + LLM + Supabase)
- Seed script (against test database or mocked Supabase)

### Frontend Tests

- **Component tests** (React Testing Library): login page, dashboard, session list, empty states, error states
- **Middleware test**: auth guard redirect behavior

### Smoke Tests

- CI workflow YAML validation (act or manual inspection)
- Migration applies and rolls back cleanly
- Settings loads with valid .env.example values

### Test Organization

```
apps/backend/tests/
├── unit/
│   ├── test_chunker.py          # Unit + property tests
│   ├── test_settings.py         # Unit + property tests
│   ├── test_repository.py       # Unit + property tests (mocked client)
│   ├── test_transcriber.py      # Unit + property tests
│   ├── test_extractor.py        # Unit + property tests
│   └── test_rag.py              # Unit + property tests
├── integration/
│   ├── test_ingest_endpoint.py
│   ├── test_job_endpoint.py
│   └── test_chat_endpoint.py
└── conftest.py                  # Shared fixtures, mocks

apps/web/
├── __tests__/
│   ├── login.test.tsx
│   ├── dashboard.test.tsx
│   └── middleware.test.ts
```
