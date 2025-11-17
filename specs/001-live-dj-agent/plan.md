# Implementation Plan: Live DJ agent

**Branch**: `001-live-dj-agent` | **Date**: 2025-11-16 | **Spec**: `specs/001-live-dj-agent/spec.md`
**Input**: Live DJ agent: radio-style frontend with artwork; LLM generates music scripts via https://strudel.cc (dev test via Ollama)

## Summary

Build a live DJ agent: a radio-styled frontend (Svelte) and a FastAPI backend that drives a live stream of generated music/playlist scripts. The backend will fetch or generate scripts from a remote LLM provider (strudel) or a local LLM emulator (Ollama during development). The frontend subscribes to live updates over WebSocket/SSE so the UI reflects the current track and artwork live. A small SQLite DB persists playlists, track metadata, and session state.

Key elements:
- Svelte frontend with ``/radio`` page that shows current track, artwork, and controls (play, pause, skip)
- FastAPI server exposing REST+WebSocket endpoints for playback, control, and generated script management
- SQLite DB (SQLAlchemy) for persistent metadata
- LLM integration abstracted behind a provider interface; default: HTTP (strudel) + local test provider (Ollama)
- Docker Compose file for the full stack with optional LLM service (Ollama or text-generation container)

## Technical Context

**Language/Version**:
- Frontend: Node 20+, Svelte 5
- Backend: Python 3.12+ (FastAPI, Uvicorn)

**Primary Dependencies**:
- Frontend: Svelte Kit, Playwright, Vitest
- Backend: FastAPI, SQLAlchemy (or Tortoise), Alembic (optional for migrations), HTTPX, uvicorn, websockets
- LLM: HTTP client integration (strudel API) + Ollama dev-mode setup (local)

**Storage**:
- SQLite for development and small deployments; optionally make DB layer pluggable for PostgreSQL in cloud deployment

**Testing**:
- Unit tests: pytest, pytest-asyncio for backend functions
- Integration tests: backend REST endpoints (pytest-asyncio) and contract tests for LLM responses mocked
- E2E: Playwright for the Svelte frontend playback and UI tests

**Target Platform**:
- Docker Compose for local dev and simple deployment. Host on Mac/Linux; the Docker Compose file will include optional model service for Ollama (or a stub container to simulate strudel).

**Performance Goals**:
- Target < 200ms median response for control endpoints; WebSocket updates to the frontend within 1s of backend changes.

**Constraints**:
- LLM inference latency depends on provider; streaming vs batch generation must be configurable
- Allow both short-interval polling for compatibility and WebSocket streaming for low-latency updates

## Constitution Check

The plan includes explicit steps to satisfy the project constitution:
- Test-First: Add unit tests (backend), component tests and E2E tests (Playwright) for the stream experience.
- Component-First: Svelte components for Player, TrackCard, Playlist are self-contained and documented.
- Developer Tooling: `npm run dev` for frontend, `uvicorn` for backend; `npm run check` runs formatting, lint; `pytest` and Playwright run in CI.
- Observability: Backends expose `/health` and `/metrics`; logging configured with structured JSON, and HTTP errors are surfaced with helpful messages.
- Breaking Changes: Public websocket/RPC and REST endpoints will include version identifiers; migration notes will be authored if needed.

## Project Structure

```
specs/001-live-dj-agent/
  ├── spec.md
  ├── plan.md
  └── research.md
frontend/               # Svelte app
  ├── src/
  │  ├── routes/radio/  # Player page
  │  └── components/    # Player, TrackCard, Artwork
  └── e2e/              # Playwright tests
backend/                # FastAPI app
  ├── app/
  │  ├── main.py
  │  ├── api/
  │  ├── models/
  │  ├── services/      # llm provider, playback, ws manager
  │  └── tests/
  └── docker/           # backend Dockerfile
docker-compose.yml
README.md               # quickstart & deployment steps
```

Structure Decision: We will keep the frontend and backend in separate top-level directories (single repository monorepo). SQLite remains local and is accessed by the FastAPI service. The backend runs as a separate service in Docker Compose and exposes an HTTP API and a WebSocket endpoint for live updates.

## Data Model (high-level)

- Track
  - id: uuid
  - title: string
  - artist: optional
  - artwork_url: string
  - script: string (LLM generated)
  - generated_by: string (llm provider identifier)
  - created_at, updated_at

- PlaylistEntry
  - id: uuid
  - track_id: foreign key
  - position: int
  - scheduled_at: datetime (optional)

- StreamState
  - playing: bool
  - current_track_id: uuid
  - position: float (seconds)
  - last_updated_at

## Contracts (REST & WebSocket)

REST endpoints:
- GET /api/now-playing — Returns the current track and state
- GET /api/tracks — List tracks
- GET /api/tracks/{id} — Get track details and script
- POST /api/controls/play — Start playback
- POST /api/controls/pause — Pause playback
- POST /api/controls/skip — Skip track
- POST /api/generate — Request generation of a track script; accepts provider hints
- GET /api/health — Health check

Websocket:
- /ws/stream — Clients connect to receive pushed updates for live stream; server emits `now_playing` events and `state_update` events, and accepts `control` messages from authorized clients.

Provider integrations:
- POST /api/providers/ollama/config — Optional endpoint to set local dev provider for LLM (dev only)

Security & Authorization:
- For MVP keep read endpoints open; control endpoints require Bearer token via X-API-KEY header (AUTH_TOKEN env var) until OAuth/SSO is added later.

## Quickstart (developer)

Prereqs: Docker, Node, Python 3.12+, git

Dev steps (local):
1. Install+run Ollama or another LLM service locally, or mock the strudel endpoint (dev only).
2. Start Docker Compose: `docker compose up --build` — this starts backend, frontend, and optional llm stub
3. Open http://localhost:5173/radio to view the frontend
4. To run unit tests: `npm run test:unit` (frontend) and `pytest` (backend)

## Phase-by-Phase Tasks

### Phase 1: Setup (Shared Infrastructure)
1. Add backend skeleton: FastAPI app + basic API routes and unary WebSocket
2. Add frontend route: `routes/radio/+page.svelte` with Player components and placeholder data
3. Configure SQLite, SQLAlchemy models for Track, PlaylistEntry, and StreamState
4. Add linter and formatter setups (ESLint + Prettier + isort/ruff), and `npm run check` verification

### Phase 2: Foundational (Blocking)
1. Implement LLM provider interface: HTTP client for strudel + local Ollama adapter (dev only)
2. Add playback service & state management with WebSocket manager for clients
3. CRUD endpoints for tracks and playlist + unit tests for service logic
4. Add health and metrics endpoints, structured logging
5. Add Docker Compose and Dockerfiles for backend and frontend

### Phase 3: P1 (MVP Live Radio Experience)
1. Implement live-updates websocket interface; backend publishes `now_playing` on track change
2. Implement frontend subscription to WS and update UI with track/script/artwork
3. Create generator UI (admin) to trigger `POST /api/generate` for new tracks
4. Write E2E Playwright tests that start a track and verify UI updates

### Phase 4: P2 (Polish & Production-readiness)
1. Add auth/authorization for control endpoints (Bearer token via X-API-KEY header), add PR tasks for migration if breaking
2. Add database migrations and production DB switch-out documentation
3. Add observability docs and tests for performance
4. Add Docker Compose overrides for development/production

### Phase 5: P3 (Optional Enhancements)
1. Add playlist scheduling, track transitions, crossfading, or support multiple streams
2. Add telemetry, APM, and logging integration

## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| WebSocket+Polling | Needed for low-latency; fallback ensures compatibility | Poll-only approach has higher UI latency and poor UX for live stream.
| Local LLM Integration (Ollama) | Local dev test environment & reproducible generation | Relying purely on cloud strudel increases developer friction and cost

## Acceptance Criteria

- SC-001: The frontend displays the current track, artwork and LLM script within 1s of backend changes over WebSocket.
- SC-002: Backend has unit/integration tests for all service logic and a minimum passing set of E2E tests for main flows.
- SC-003: Docker Compose boots all services (backend, frontend, optional llm test provider) and responders return healthy status within 10s.

## Deliverables

1. `frontend/` Svelte app with `radio` page and components
2. `backend/` FastAPI app with RESTs and Websocket interface
3. SQLite persistence and SQLAlchemy models + tests
4. `docker-compose.yml` with optional LLM provider for local dev
5. Playwright E2E tests
6. Documentation: Quickstart, PR template for Constitution compliance, and notes for deploying to production
