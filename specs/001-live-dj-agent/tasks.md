# Tasks: Live DJ agent

**Input**: Design documents from `specs/001-live-dj-agent/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md

**Tests**: Tests are included as this is a new feature with explicit testing requirements per the Constitution.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Web app**: `backend/` and `frontend/` at repository root
- Backend: `backend/app/` for Python FastAPI code
- Frontend: `frontend/src/` for Svelte code
- Shared: `docker-compose.yml`, `README.md` at root

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Create backend directory structure: `backend/app/`, `backend/app/api/`, `backend/app/models/`, `backend/app/services/`, `backend/tests/`
- [ ] T002 [P] Create frontend directory structure: `frontend/src/routes/radio/`, `frontend/src/components/`, `frontend/e2e/`
- [ ] T003 Initialize Python backend: `backend/pyproject.toml` with FastAPI, SQLAlchemy, uvicorn, pytest dependencies
- [ ] T004 [P] Initialize frontend: update `frontend/package.json` for Svelte Kit dependencies if needed
- [ ] T005 [P] Add backend linting/formatting: `backend/pyproject.toml` with ruff and isort config
- [ ] T006 [P] Add CI workflow: `.github/workflows/ci.yml` that runs `npm run check` (frontend lint/format/types), `pytest` (backend tests), and Playwright (E2E tests); PRs MUST be blocked on failure
- [ ] T007 Create `docker-compose.yml` skeleton with backend and frontend services
- [ ] T008 [P] Create backend Dockerfile: `backend/Dockerfile` for Python FastAPI app
- [ ] T009 [P] Create frontend Dockerfile: `frontend/Dockerfile` for Svelte build/serve

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T010 Setup SQLAlchemy base and database connection in `backend/app/database.py`
- [ ] T011 [P] Create Track model in `backend/app/models/track.py` with id, title, artist, artwork_url, script, generated_by, timestamps
- [ ] T012 [P] Create PlaylistEntry model in `backend/app/models/playlist.py` with id, track_id, position, scheduled_at
- [ ] T013 [P] Create StreamState model in `backend/app/models/stream_state.py` with playing, current_track_id, position, last_updated_at
- [ ] T014 Create LLM provider interface in `backend/app/services/llm_provider.py` with abstract base class
- [ ] T015 [P] Implement Strudel HTTP adapter in `backend/app/services/strudel_provider.py`
- [ ] T016 [P] Implement Ollama dev adapter in `backend/app/services/ollama_provider.py`
- [ ] T017 Create WebSocket manager service in `backend/app/services/websocket_manager.py` for connection management
- [ ] T018 Create playback service in `backend/app/services/playback_service.py` for state management
- [ ] T019 Add health endpoint in `backend/app/api/health.py` with GET /api/health
- [ ] T020 [P] Setup structured logging config in `backend/app/logging_config.py`
- [ ] T021 Create main FastAPI app in `backend/app/main.py` with CORS, logging, and route registration
- [ ] T022 [P] Add unit tests for Track model in `backend/tests/test_models_track.py`
- [ ] T023 [P] Add unit tests for LLM provider interface in `backend/tests/test_llm_provider.py`

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Live play (Priority: P1) 🎯 MVP

**Goal**: Deliver a live radio experience where users can see track metadata, artwork, script, and control playback

**Independent Test**: Open `/radio`, connect to backend, verify UI displays track info and updates on skip within 1s

### Tests for User Story 1 ⚠️

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [ ] T024 [P] [US1] Contract test for GET /api/now-playing in `backend/tests/test_api_now_playing.py`
- [ ] T025 [P] [US1] Integration test for WebSocket /ws/stream in `backend/tests/test_websocket_stream.py`
- [ ] T026 [P] [US1] E2E test for radio page in `frontend/e2e/radio.spec.ts` - verify track display and skip functionality

### Implementation for User Story 1

- [ ] T027 [US1] Implement GET /api/now-playing endpoint in `backend/app/api/now_playing.py`
- [ ] T028 [US1] Implement WebSocket /ws/stream endpoint in `backend/app/api/websocket.py`
- [ ] T029 [P] [US1] Create Player component in `frontend/src/components/Player.svelte` with play/pause/skip controls
- [ ] T030 [P] [US1] Create TrackCard component in `frontend/src/components/TrackCard.svelte` for metadata display
- [ ] T031 [P] [US1] Create Artwork component in `frontend/src/components/Artwork.svelte` for album art
- [ ] T032 [US1] Create radio route page in `frontend/src/routes/radio/+page.svelte` integrating Player and TrackCard
- [ ] T033 [US1] Implement WebSocket client service in `frontend/src/lib/websocket.ts` with reconnection logic
- [ ] T034 [US1] Add playback state store in `frontend/src/lib/stores/playback.ts` using Svelte stores
- [ ] T035 [US1] Wire up Player controls to POST /api/controls/* endpoints
- [ ] T036 [US1] Implement POST /api/controls/play endpoint in `backend/app/api/controls.py`
- [ ] T037 [US1] Implement POST /api/controls/pause endpoint in `backend/app/api/controls.py`
- [ ] T038 [US1] Implement POST /api/controls/skip endpoint in `backend/app/api/controls.py`
- [ ] T039 [US1] Add error handling and fallback UI for disconnects in Player component
- [ ] T040 [US1] Add structured logging for control actions in playback service

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently - MVP deliverable!

---

## Phase 4: User Story 2 - LLM script generation (Priority: P2)

**Goal**: Enable operators to generate new tracks via LLM provider with persistence

**Independent Test**: POST to /api/generate, verify track created in DB with script content

### Tests for User Story 2 ⚠️

- [ ] T041 [P] [US2] Contract test for POST /api/generate in `backend/tests/test_api_generate.py` with mocked LLM
- [ ] T042 [P] [US2] Integration test for Ollama provider in `backend/tests/test_ollama_integration.py`

### Implementation for User Story 2

- [ ] T043 [P] [US2] Create track generation service in `backend/app/services/track_generator.py` with retry logic and cache-next-track fallback on LLM provider failure
- [ ] T044 [US2] Implement POST /api/generate endpoint in `backend/app/api/generate.py`
- [ ] T045 [US2] Add exponential backoff retry decorator in `backend/app/utils/retry.py`
- [ ] T046 [US2] Add LLM provider configuration via environment variables in `backend/app/config.py`
- [ ] T047 [P] [US2] Add optional POST /api/providers/ollama/config endpoint in `backend/app/api/providers.py` for dev config
- [ ] T048 [P] [US2] Create admin/generation UI component in `frontend/src/components/GenerateTrack.svelte`
- [ ] T049 [US2] Add generation form to radio page or create `/admin` route in `frontend/src/routes/admin/+page.svelte`
- [ ] T050 [US2] Add error logging and provider status tracking in track generator service
- [ ] T051 [US2] Update docker-compose.yml to include optional Ollama service (image: ollama/ollama:latest, port 11434, see research.md)

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently

---

## Phase 5: User Story 3 - Persistence & Playlist (Priority: P3)

**Goal**: Enable browsing track history and ensure state persists across restarts

**Independent Test**: Query GET /api/tracks, verify tracks exist; restart backend, verify current_track restored

### Tests for User Story 3 ⚠️

- [ ] T052 [P] [US3] Contract test for GET /api/tracks in `backend/tests/test_api_tracks.py`
- [ ] T053 [P] [US3] Integration test for persistence after restart in `backend/tests/test_persistence.py`

### Implementation for User Story 3

- [ ] T054 [P] [US3] Implement GET /api/tracks endpoint in `backend/app/api/tracks.py` with pagination
- [ ] T055 [P] [US3] Implement GET /api/tracks/{id} endpoint in `backend/app/api/tracks.py`
- [ ] T056 [US3] Add track repository/service in `backend/app/services/track_service.py` for CRUD operations
- [ ] T057 [US3] Implement state restoration on startup in `backend/app/main.py` lifespan event
- [ ] T058 [P] [US3] Create TrackList component in `frontend/src/components/TrackList.svelte`
- [ ] T059 [P] [US3] Add `/tracks` route in `frontend/src/routes/tracks/+page.svelte` for browsing history
- [ ] T060 [US3] Add playlist management service in `backend/app/services/playlist_service.py`
- [ ] T061 [US3] Wire TrackList to fetch from GET /api/tracks

**Checkpoint**: All user stories should now be independently functional

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories and production readiness

- [ ] T062 [P] Add authentication middleware in `backend/app/middleware/auth.py` with Bearer token validation (X-API-KEY header)
- [ ] T063 Update control endpoints to require Bearer token (X-API-KEY header) in `backend/app/api/controls.py`
- [ ] T064 [P] Add database migrations setup with Alembic in `backend/migrations/`
- [ ] T065 Create migration for initial schema in `backend/migrations/versions/001_initial.py`
- [ ] T066 [P] Add production Docker Compose override in `docker-compose.prod.yml`
- [ ] T067 [P] Update README.md with quickstart instructions and deployment guide
- [ ] T068 [P] Add PR template in `.github/pull_request_template.md` with Constitution checklist
- [ ] T069 [P] Add /api/metrics endpoint for Prometheus in `backend/app/api/metrics.py`
- [ ] T070 Add performance logging and monitoring for LLM requests
- [ ] T071 [P] Add CSS/styling to Player and TrackCard components
- [ ] T072 [P] Add accessibility labels and ARIA attributes to interactive components
- [ ] T073 Run E2E test suite validation
- [ ] T074 Add docker-compose health checks for all services
- [ ] T075 Document breaking changes and migration steps if any

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3-5)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Phase 6)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) - May integrate with US1 but should be independently testable
- **User Story 3 (P3)**: Can start after Foundational (Phase 2) - May integrate with US1/US2 but should be independently testable

### Within Each User Story

- Tests MUST be written and FAIL before implementation
- Models before services
- Services before endpoints
- Core implementation before integration
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel (within Phase 2)
- Once Foundational phase completes, all user stories can start in parallel (if team capacity allows)
- All tests for a user story marked [P] can run in parallel
- Models within a story marked [P] can run in parallel
- Different user stories can be worked on in parallel by different team members

---

## Parallel Example: User Story 1

```bash
# Launch all tests for User Story 1 together:
Task T024: "Contract test for GET /api/now-playing in backend/tests/test_api_now_playing.py"
Task T025: "Integration test for WebSocket /ws/stream in backend/tests/test_websocket_stream.py"
Task T026: "E2E test for radio page in frontend/e2e/radio.spec.ts"

# Launch all components for User Story 1 together:
Task T029: "Create Player component in frontend/src/components/Player.svelte"
Task T030: "Create TrackCard component in frontend/src/components/TrackCard.svelte"
Task T031: "Create Artwork component in frontend/src/components/Artwork.svelte"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Test User Story 1 independently
5. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test independently → Deploy/Demo
4. Add User Story 3 → Test independently → Deploy/Demo
5. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1
   - Developer B: User Story 2
   - Developer C: User Story 3
3. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Verify tests fail before implementing
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Constitution compliance: Tests added, components documented, CI passing, observability included
