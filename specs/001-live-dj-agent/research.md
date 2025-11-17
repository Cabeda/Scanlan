# Research: Live DJ agent decisions

## Decision: HTTP & WebSocket architecture
- Decision: Use FastAPI for REST and WebSocket server patterns.  WebSocket (`/ws/stream`) is the recommended default for pushing live updates, with a short-interval polling fallback for clients without websocket support.
- Rationale: WebSocket provides low-latency updates and supports push-based updates for near-real-time UI rendering. Polling is a fallback for tight environments.
- Alternatives considered: Server-Sent Events (SSE) — SSE is one-way and lacks broad compatibility for two-way control; WebSocket provides two-way control which is useful for implementing client control messages.

## Decision: LLM provider & local dev mock
- Decision: Abstract LLM provider behind an interface with an HTTP adapter for `strudel` and a local `ollama` adapter (dev only). Use environment variable to pick provider.
- Rationale: Keeps server code provider-agnostic, allows devs to switch to local training models and minimize costs. Ollama or model container provides deterministic dev behavior.
- Alternatives considered: Hosting a full text-generation service inside Docker; chosen to keep backend flexible and pluggable.

## Decision: DB
- Decision: SQLite for local dev and MVP (persist tracks and playlist). Keep data access via SQLAlchemy and build adapters for PostgreSQL later.
- Rationale: SQLite is low-friction, runs in Docker, and suits MVP needs. If scaling is required, rewire SQLAlchemy connection string.

## Decision: Deployment & Local Docker
- Decision: Provide a Docker Compose file that can optionally start an `ollama` or `text-generation` container and run services behind it.
- Rationale: Simplifies onboarding for devs and replicates local environment for integration tests; gives a local LLM provider option.

## Tests & CI
- Unit & Integration: `pytest` for backend; `vitest` + Playwright for e2e in CI.
- Smoke tests: Health endpoints and `GET /api/now-playing` to verify end-to-end flow.
- CI gating: `npm run check` + linting + unit+e2e tests. Ensure PRs include Constitution checks outlined in spec.

## Additional notes
- Using `uvicorn` in debug mode locally; ensure Uvicorn reload is enabled in dev (`uvicorn --reload`) and disables in production.
- Structured logs via standard logging with JSON formatter; consider adding `prometheus` exporter or `/metrics` endpoint later.
