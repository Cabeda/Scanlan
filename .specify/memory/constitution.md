<!--
Sync Impact Report:
- Version change: N/A → 1.0.0
- Modified principles: placeholder → concrete set (Component-First; Test-First; Developer Experience; Observability & Error Handling; Versioning & Breaking Changes)
- Added sections: Security & Performance Constraints, Development Workflow
- Removed sections: none
- Templates requiring updates: .specify/templates/plan-template.md ✅ updated, .specify/templates/spec-template.md ✅ updated, .specify/templates/tasks-template.md ✅ updated, .specify/templates/agent-file-template.md ⚠ pending manual review
- Follow-up TODOs: agent-file-template.md review; ensure README docs updated where necessary
-->

# Scanlan Constitution

## Core Principles

### Component-First Design (I)
Components, pages, and modules MUST be designed to be self-contained, well-documented, and independently testable. Each component MUST define a minimal public API and clearly documented inputs/outputs. Accessibility, maintainability, and reusability are prioritized over premature generalization.

### Test-First Development (II) (NON-NEGOTIABLE)
All significant work MUST be driven by tests. Tests (unit, integration, and e2e where applicable) MUST be added or updated before implementation. New features MUST include acceptance tests reflecting real user scenarios. PRs MUST not lower the test coverage without explicit justification and approval.

### Developer Experience & Tooling (III)
The repository MUST provide clear, documented developer workflows and tooling to simplify contribution and review. The project MUST enforce linting, formatting, and type-checking in CI (e.g., `npm run check`). PRs SHOULD be focused, documented, and small enough to review comfortably.

### Observability & Error Handling (IV)
Production and development code MUST provide meaningful error messages and structured logging/telemetry where appropriate. The UI MUST include sensible error boundaries for recoverable faults. These measures help rapid diagnosis and improve overall resilience and user experience.

### Semantic Versioning & Breaking Changes (V)
Project releases MUST follow Semantic Versioning (MAJOR.MINOR.PATCH). Breaking changes to public APIs, UX, or contracts MUST be documented in PRs and changelogs and MUST follow the project's approval workflow for version bumps.

## Security & Performance Constraints
Security and performance MUST be considered during design and implementation. The project MUST run dependency vulnerability scanning and update dependencies responsibly. Security-sensitive or high-risk changes MUST require explicit review and a mitigation plan. Performance targets SHOULD be defined for critical user flows and validated as part of acceptance criteria.

## Development Workflow
Contributors MUST follow the repository's branching and PR workflow: use descriptive branch names (e.g., `feat/`, `fix/`, `chore/`), write clear PR descriptions, and include testing instructions. PRs MUST pass CI checks before merging (lint, format, tests). A minimum of one code review is required from a maintainer or experienced contributor. Changes introducing breaking behavior MUST include a migration plan and a changelog entry.

## Governance
This Constitution defines the project's mandatory rules and practices. Amendments MUST be proposed as PRs that clearly describe the rational and migration steps.

**Amendment & Version Policy**
- MAJOR: Governance changes that break prior contract (e.g., remove or fundamentally redefine a principle).
- MINOR: Added principles or materially expanded guidance.
- PATCH: Wording clarifications, typos, or non-semantic refinements.

**Compliance & Reviews**
- All PRs MUST pass CI, including lint, formatting, and tests.
- Any PR proposing a breaking change MUST include a migration plan and changelog entry, and require at least one maintainer review.
- Security-sensitive PRs MUST include a risk assessment and planned mitigations.

**Version**: 1.0.0 | **Ratified**: 2025-11-16 | **Last Amended**: 2025-11-16

<!-- End of Constitution -->
 
