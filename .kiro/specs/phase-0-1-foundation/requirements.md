# Requirements Document

## Introduction

This document specifies the requirements for completing Phase 0 (frontend + seed data) and building Phase 1 (Solid Foundation) of RPG Chronicle. Phase 0 completion delivers a working frontend with Discord login and session visibility. Phase 1 delivers organized, testable backend code with proper configuration, async patterns, an audio-to-knowledge pipeline (transcription, entity extraction, chunking), a basic RAG chat endpoint, async job processing, and CI/CD automation.

## Glossary

- **Pipeline**: The backend processing flow that takes session audio/text and produces embeddings, entities, and relations stored in Supabase
- **Supabase_Auth**: The authentication service provided by Supabase that handles Discord OAuth login without custom auth code
- **Chunker**: A service that splits transcript text into overlapping segments suitable for embedding and retrieval
- **Embedder**: A service that generates vector embeddings from text using the OpenAI text-embedding-3-small model
- **Transcriber**: A service that converts audio files to text using the OpenAI Whisper API
- **Entity_Extractor**: A service that identifies characters, locations, factions, items, and events from session transcript text using Claude Haiku
- **Audio_Service**: A service that downloads and merges audio tracks using ffmpeg
- **ARQ_Worker**: An async job queue worker (using the ARQ library) that processes long-running pipeline tasks in the background
- **Repository**: A module that encapsulates database query logic, providing typed functions for reading/writing specific tables
- **RAG_Chat**: A retrieval-augmented generation endpoint that performs vector similarity search on session_chunks and generates an LLM response
- **Settings**: A Pydantic BaseSettings class that provides typed, validated configuration from environment variables
- **Campaign**: A tabletop RPG campaign tied to a Discord server, containing sessions and members
- **Session**: A single RPG game recording tied to a campaign, progressing through statuses: recording → processing → indexing → ready
- **Entity**: A named thing extracted from session text (character, location, faction, item, event, secret, or concept)
- **Entity_Relation**: A directional relationship between two entities (e.g., "belongs_to", "located_in", "allied_with")
- **CI_Pipeline**: A GitHub Actions workflow that runs linting, type checking, and tests on every push and pull request
- **Web_App**: The Next.js 15 frontend application using App Router
- **Seed_Script**: A script that populates the database with sample data for development and testing
- **Migration_002**: The SQL migration that creates entities, entity_relations, and chat_queries tables
- **Git_Workflow**: The branch protection and PR rules enforced on the main branch
- **Async_Supabase_Client**: The async singleton Supabase client that replaces the current sync client

## Requirements

### Requirement 1: Discord OAuth Login

**User Story:** As a player, I want to log in with my Discord account, so that I can access my campaign data without creating a separate account.

#### Acceptance Criteria

1. WHEN a user navigates to the login page, THE Web_App SHALL display a "Sign in with Discord" button that initiates the Supabase Auth OAuth flow
2. WHEN Supabase Auth completes the Discord OAuth flow successfully, THE Web_App SHALL redirect the authenticated user to the dashboard page within 3 seconds of receiving the OAuth callback
3. IF the Discord OAuth flow fails (user denies permission, network error, or Supabase Auth returns an error), THEN THE Web_App SHALL display an error message indicating the login failed and keep the user on the login page with the option to retry
4. WHEN an unauthenticated user attempts to access any page other than the login page, THE Web_App SHALL redirect the user to the login page
5. WHEN an authenticated user clicks the sign-out button, THE Web_App SHALL end the Supabase Auth session and redirect to the login page

### Requirement 2: Session List Page

**User Story:** As a player, I want to see a list of sessions for my campaigns, so that I can track what has been recorded and processed.

#### Acceptance Criteria

1. WHEN an authenticated user navigates to the dashboard, THE Web_App SHALL display a list of campaigns the user belongs to (queried via campaign_members where discord_user_id matches the logged-in user)
2. WHEN a user selects a campaign, THE Web_App SHALL display the sessions for that campaign ordered by session_number descending, showing a maximum of 50 sessions per page
3. WHILE a campaign is selected and has sessions, THE Web_App SHALL display each session with its title, session_number, status (one of: recording, processing, indexing, ready, error), and recorded_at date formatted in the user's locale (e.g., "Jan 15, 2025")
4. WHILE the user has no campaigns, THE Web_App SHALL display an empty state message indicating that the user is not a member of any campaigns
5. WHILE a selected campaign has no sessions, THE Web_App SHALL display an empty state message indicating that no sessions have been recorded for that campaign
6. IF the data fetch for campaigns or sessions fails, THEN THE Web_App SHALL display an error message indicating that the data could not be loaded and provide a retry option

### Requirement 3: Seed Data Script

**User Story:** As a developer, I want a script that populates the database with sample data, so that I can test the frontend and backend without manual data entry.

#### Acceptance Criteria

1. WHEN the seed script is executed, THE Seed_Script SHALL insert at least one campaign, two campaign_members (one with role "gm", one with role "player"), two sessions (one with status "ready", one with status "processing"), and at least two session_chunks per "ready" session with valid 1536-dimension embedding vectors
2. THE Seed_Script SHALL be idempotent by using fixed UUIDs for all seeded records and performing upserts (insert on conflict do nothing or update), so that running it multiple times produces the same database state without duplicating data
3. THE Seed_Script SHALL use the Supabase service key (read from the SUPABASE_SERVICE_KEY environment variable) to bypass RLS and write directly to the campaigns, campaign_members, sessions, and session_chunks tables
4. IF the Seed_Script fails to connect to Supabase or any insert operation fails, THEN THE Seed_Script SHALL exit with a non-zero exit code and print an error message indicating which table and operation failed

### Requirement 4: Pydantic Settings for Typed Configuration

**User Story:** As a developer, I want typed, validated configuration from environment variables, so that missing or invalid configuration fails fast at startup instead of at runtime.

#### Acceptance Criteria

1. THE Settings SHALL declare fields for NEXT_PUBLIC_SUPABASE_URL, SUPABASE_SERVICE_KEY, OPENAI_API_KEY, ANTHROPIC_API_KEY, and REDIS_URL, loading each from the corresponding environment variable
2. THE Settings SHALL treat NEXT_PUBLIC_SUPABASE_URL, SUPABASE_SERVICE_KEY, and OPENAI_API_KEY as required fields and ANTHROPIC_API_KEY and REDIS_URL as optional fields with a default value of None
3. WHEN the application starts and a required environment variable is missing or set to an empty string, THE Settings SHALL raise a validation error that names each missing variable before any request is served
4. IF a URL field (NEXT_PUBLIC_SUPABASE_URL, REDIS_URL) is provided, THEN THE Settings SHALL validate that the value begins with a valid scheme (https:// for Supabase, redis:// or rediss:// for Redis) and raise a validation error otherwise
5. THE Settings SHALL provide a cached singleton instance via a module-level function so that configuration is parsed exactly once and reused across all callers
6. WHEN the existing client modules (openai_client, supabase_client) are refactored, THE Settings SHALL be the sole source of configuration values, replacing all direct os.environ.get calls

### Requirement 5: Async Supabase Client Singleton

**User Story:** As a developer, I want an async Supabase client, so that database calls do not block the event loop in the async FastAPI application.

#### Acceptance Criteria

1. WHEN the async Supabase client is first requested, THE Async_Supabase_Client SHALL be initialized once using the validated SUPABASE_URL and SUPABASE_SERVICE_KEY from Settings and return an AsyncClient instance
2. THE Async_Supabase_Client SHALL use the supabase-py async client (AsyncClient) instead of the synchronous Client
3. WHEN multiple parts of the application request the Supabase client, THE Async_Supabase_Client SHALL return the same singleton instance (identical object reference)
4. THE Async_Supabase_Client SHALL replace the current synchronous get_supabase_client function used in the ingest endpoint
5. IF the SUPABASE_URL or SUPABASE_SERVICE_KEY is missing or invalid at initialization time, THEN THE Async_Supabase_Client SHALL raise an error indicating which configuration value is missing or invalid

### Requirement 6: Repository Pattern for Database Queries

**User Story:** As a developer, I want database queries encapsulated in repository functions, so that the API layer stays thin and query logic is reusable and testable.

#### Acceptance Criteria

1. THE Repository SHALL provide typed async functions for: inserting session_chunks, querying sessions by campaign_id, querying campaigns by discord_user_id, inserting entities, and inserting entity_relations, where each function has explicit parameter type annotations and return type annotations
2. THE Repository SHALL accept the async Supabase client as a parameter (dependency injection) so that tests can provide a mock client
3. IF a database operation raises an exception from the Supabase client, THEN THE Repository SHALL raise a custom exception that includes the table name, the operation attempted (insert or query), and the original error message
4. THE Repository SHALL return Pydantic models (not raw dicts) from query functions
5. WHEN a query function matches zero rows, THE Repository SHALL return an empty list rather than raising an exception or returning None

### Requirement 7: Improved Chunker with Unit Tests

**User Story:** As a developer, I want a chunker that splits text at sentence boundaries, so that chunks preserve semantic meaning instead of cutting mid-word.

#### Acceptance Criteria

1. THE Chunker SHALL split text into chunks at sentence boundaries, where a sentence boundary is defined as a period, exclamation mark, or question mark followed by at least one whitespace character or end-of-string, grouping consecutive sentences together until adding the next sentence would exceed the maximum chunk size
2. THE Chunker SHALL produce chunks that do not exceed the configured maximum chunk size in characters (default 1000), except when a single sentence exceeds the maximum chunk size as described in criterion 5
3. THE Chunker SHALL produce overlapping chunks where the overlap consists of the final sentences of the previous chunk whose combined length is closest to but does not exceed the configured overlap size (default 200 characters), ensuring the overlap always contains whole sentences
4. WHEN the input text is empty, THE Chunker SHALL return an empty list
5. WHEN the input text contains a single sentence longer than the maximum chunk size, THE Chunker SHALL include that sentence as a single chunk without splitting it, allowing that chunk to exceed the maximum chunk size
6. THE Chunker SHALL guarantee that concatenating the non-overlapping portions of all chunks in order produces a string that is character-for-character identical to the original input text (round-trip property)
7. IF the configured overlap size is greater than or equal to the configured maximum chunk size, THEN THE Chunker SHALL raise a validation error before processing

### Requirement 8: Transcriber Service

**User Story:** As a developer, I want a service that converts audio files to text using the Whisper API, so that recorded sessions can be processed by the pipeline.

#### Acceptance Criteria

1. WHEN given a file path to an audio file, THE Transcriber SHALL call the OpenAI Whisper API and return the transcribed text as a string
2. THE Transcriber SHALL support audio files in mp3, mp4, m4a, wav, and webm formats
3. IF the audio file does not exist at the given path, THEN THE Transcriber SHALL raise a FileNotFoundError with the path included in the message
4. IF the Whisper API returns an error, THEN THE Transcriber SHALL raise an exception containing the API error message and status code
5. THE Transcriber SHALL accept an optional language hint parameter as an ISO 639-1 code (e.g., "en", "es"); when not provided, Whisper auto-detects the language
6. IF the audio file format is not one of the supported formats (mp3, mp4, m4a, wav, webm), THEN THE Transcriber SHALL raise a ValueError indicating the unsupported format and listing the accepted formats
7. IF the audio file exceeds 25 MB, THEN THE Transcriber SHALL raise a ValueError indicating the file size exceeds the Whisper API maximum limit

### Requirement 9: Entity Extractor Service

**User Story:** As a developer, I want a service that extracts named entities and their relationships from transcript text, so that the knowledge graph can be built automatically.

#### Acceptance Criteria

1. WHEN given a text chunk, THE Entity_Extractor SHALL call Claude Haiku with a structured prompt requesting JSON output and return a list of extracted entities (each with name, type, and description)
2. THE Entity_Extractor SHALL extract entities of types: character, location, faction, item, event, secret, and concept
3. THE Entity_Extractor SHALL return entity relationships as a list of tuples (source_name, relation_type, target_name, description)
4. WHEN Claude Haiku returns a malformed response (not valid JSON), THE Entity_Extractor SHALL retry once, and if the retry also fails, raise an exception with the raw response attached
5. THE Entity_Extractor SHALL include campaign context (campaign name and a list of previously known entity names and types for that campaign) in the prompt so that the model can reference existing entities rather than creating duplicates
6. FOR ALL valid transcript text inputs, THE Entity_Extractor SHALL return entities where each entity type is one of the allowed types defined in the entities table schema
7. WHEN the input text chunk contains no identifiable entities, THE Entity_Extractor SHALL return an empty list of entities and an empty list of relationships without raising an error
8. THE Entity_Extractor SHALL accept text chunks of up to 4000 characters and reject inputs exceeding this limit by raising a validation error before making the API call

### Requirement 10: Audio Service

**User Story:** As a developer, I want a service that downloads audio from URLs and merges multiple tracks into a single file, so that Craig Bot multi-track recordings can be processed as one transcript.

#### Acceptance Criteria

1. WHEN given a URL pointing to an audio file, THE Audio_Service SHALL download the file to a local temporary directory within 300 seconds and return the file path
2. WHEN given a list of two or more audio file paths, THE Audio_Service SHALL use ffmpeg to merge them into a single WAV audio file and return the merged file path
3. IF ffmpeg is not available on the system, THEN THE Audio_Service SHALL raise a descriptive error at the time of the merge operation
4. IF the download fails due to an HTTP error (4xx or 5xx status), THEN THE Audio_Service SHALL raise an exception including the URL and HTTP status code
5. IF the download fails due to a network-level error (DNS resolution failure, connection timeout, or connection refused), THEN THE Audio_Service SHALL raise an exception including the URL and a description of the network error
6. WHEN the merge operation completes successfully, THE Audio_Service SHALL clean up individual track files from the temporary directory
7. IF the merge operation fails, THEN THE Audio_Service SHALL clean up all downloaded track files from the temporary directory before raising the exception
8. IF given an empty list of audio file paths, THEN THE Audio_Service SHALL raise a validation error indicating that at least one audio file is required

### Requirement 11: ARQ Worker and Trigger Endpoint

**User Story:** As a developer, I want an async job queue, so that long-running pipeline tasks (transcription, extraction) run in the background without blocking the API.

#### Acceptance Criteria

1. THE ARQ_Worker SHALL connect to Redis using the REDIS_URL from Settings and process jobs from a queue named "arq:queue"
2. WHEN a POST request is made to the /jobs/process-session endpoint with a valid session_id that exists in the sessions table, THE API SHALL enqueue a pipeline job and return a job_id within 2 seconds
3. IF the session_id provided to /jobs/process-session does not exist in the sessions table, THEN THE API SHALL return an error response indicating the session was not found
4. THE ARQ_Worker SHALL execute the full pipeline for a session: download audio → transcribe → chunk → embed → extract entities → save all results
5. WHEN the ARQ_Worker begins executing a job, THE ARQ_Worker SHALL update the session status to "processing", and WHEN all pipeline steps complete successfully, update the status to "ready"
6. IF any step of the pipeline fails, THEN THE ARQ_Worker SHALL set the session status to "error" and store the failure reason (including which pipeline step failed) in the session's error_message field
7. WHEN a GET request is made to /jobs/{job_id}/status with a valid job_id, THE API SHALL return the current job status as one of: queued, running, completed, or failed
8. IF a GET request is made to /jobs/{job_id}/status with a job_id that does not exist, THEN THE API SHALL return an error response indicating the job was not found
9. IF the ARQ_Worker cannot connect to Redis at startup, THEN THE ARQ_Worker SHALL raise an error and fail to start

### Requirement 12: Database Migration 002

**User Story:** As a developer, I want the entities, entity_relations, and chat_queries tables created, so that the entity extractor and RAG chat have storage.

#### Acceptance Criteria

1. THE Migration_002 SHALL create the entities table with columns: id (uuid PK, default gen_random_uuid()), campaign_id (uuid NOT NULL, FK to campaigns ON DELETE CASCADE), name (text NOT NULL), type (text NOT NULL, CHECK constraint limiting to 'character', 'location', 'faction', 'item', 'event', 'secret', 'concept'), description (text), first_seen_session_id (uuid FK to sessions), last_seen_session_id (uuid FK to sessions), metadata (jsonb default '{}'), embedding (vector(1536)), created_at (timestamptz default now()), with a UNIQUE constraint on (campaign_id, name, type)
2. THE Migration_002 SHALL create the entity_relations table with columns: id (uuid PK, default gen_random_uuid()), campaign_id (uuid NOT NULL, FK to campaigns ON DELETE CASCADE), source_id (uuid NOT NULL, FK to entities ON DELETE CASCADE), target_id (uuid NOT NULL, FK to entities ON DELETE CASCADE), relation_type (text NOT NULL), description (text), confidence (float NOT NULL, default 1.0, CHECK constraint 0.0 <= confidence <= 1.0), session_id (uuid FK to sessions), created_at (timestamptz default now())
3. THE Migration_002 SHALL create the chat_queries table with columns: id (uuid PK, default gen_random_uuid()), campaign_id (uuid NOT NULL, FK to campaigns ON DELETE CASCADE), user_discord_id (text NOT NULL), query (text NOT NULL), response (text), sources (jsonb), latency_ms (integer), feedback (smallint), created_at (timestamptz default now())
4. THE Migration_002 SHALL create indexes on entities(campaign_id, type) and entity_relations(campaign_id, source_id, target_id)
5. THE Migration_002 SHALL be reversible with a corresponding rollback that drops chat_queries, entity_relations, and entities tables in that order

### Requirement 13: Basic RAG Chat Endpoint

**User Story:** As a player, I want to ask questions about my campaign and get answers based on session transcripts, so that I can recall events without re-reading everything.

#### Acceptance Criteria

1. WHEN a POST request is made to /chat with a query (non-empty string, maximum 1000 characters), campaign_id, and user_discord_id, THE RAG_Chat SHALL generate an embedding for the query and perform cosine similarity vector search on session_chunks filtered by campaign_id
2. WHEN the vector search returns results at or above the similarity threshold, THE RAG_Chat SHALL retrieve the top 5 most similar chunks and use them as context along with the campaign name in the LLM system prompt to generate an answer
3. WHEN the LLM generates a response, THE RAG_Chat SHALL return the generated text along with source references (session_id and chunk_index for each source chunk used)
4. WHEN a chat response is generated, THE RAG_Chat SHALL store the user_discord_id, query, response, sources, and latency_ms in the chat_queries table
5. IF no relevant chunks are found (all similarities below the configured threshold, default 0.7), THEN THE RAG_Chat SHALL return a response indicating insufficient information to answer the query without making an LLM call
6. IF the query is empty or exceeds 1000 characters, THEN THE RAG_Chat SHALL return a validation error indicating the query length constraint
7. IF the embedding generation or LLM call fails, THEN THE RAG_Chat SHALL return an error response indicating the service is temporarily unavailable without exposing internal error details
8. IF the provided campaign_id does not exist, THEN THE RAG_Chat SHALL return an error indicating the campaign was not found

### Requirement 14: GitHub Actions CI Pipeline

**User Story:** As a developer, I want automated checks on every push, so that broken code is caught before merging.

#### Acceptance Criteria

1. WHEN code is pushed to any branch, or a pull request is opened or synchronized, THE CI_Pipeline SHALL run linting (ruff check) and type checking (pyright or mypy) on the Python backend using Python 3.11+
2. WHEN code is pushed to any branch, or a pull request is opened or synchronized, THE CI_Pipeline SHALL run unit tests (pytest) on the Python backend and report a failing status if any test fails
3. WHEN code is pushed to any branch, or a pull request is opened or synchronized, THE CI_Pipeline SHALL run linting (eslint) and type checking (tsc --noEmit) on the Next.js frontend using Node.js 20+
4. IF any check fails, THEN THE CI_Pipeline SHALL report a non-success commit status so that GitHub branch protection blocks the pull request from merging
5. THE CI_Pipeline SHALL cache dependencies (uv cache for Python, pnpm store for Node.js) to reduce installation time on subsequent runs
6. THE CI_Pipeline SHALL complete all checks within 10 minutes per run

### Requirement 15: Git Workflow Evolution

**User Story:** As a developer, I want branch protection enforced on main, so that all changes go through pull requests with passing CI.

#### Acceptance Criteria

1. THE Git_Workflow SHALL require pull requests for all changes to the main branch (direct pushes and force pushes blocked, branch deletion disabled)
2. THE Git_Workflow SHALL require the CI_Pipeline status checks (linting, type checking, and tests for both backend and frontend as defined in Requirement 14) to pass before a pull request can be merged
3. THE Git_Workflow SHALL require at least one approval on pull requests before merging (self-approval acceptable for solo developer)
4. WHEN the branch protection is configured, THE Git_Workflow SHALL document the setup steps in a CONTRIBUTING.md file including: the list of required status checks, the approval policy, and step-by-step instructions to reproduce the branch protection configuration via GitHub repository settings
