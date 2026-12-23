# Implementation Roadmap

Build one verified vertical slice at a time. Each phase should end with working code, tests, updated documentation, and a reviewable commit. Do not skip safety and authorization requirements to reach a demo faster.

## Phase 0 — Product definition and repository setup
- Confirm MVP scope, supported languages, limits, and non-goals.
- Establish branch protection and issue / PR conventions.
- Deliverables: scope, roadmap, README, initial project decisions.
- Exit: scope is approved and measurable.

## Phase 1 — Architecture and technical design
- Finalize module boundaries, API contracts, domain entities, job lifecycle, and trust boundaries.
- Record major decisions as ADRs.
- Deliverables: architecture, initial ERD, sequence flows, OpenAPI outline.
- Exit: key flows and failure cases are documented.

## Phase 2 — Monorepo foundation and developer experience
- Create web, API, worker, shared, and config workspaces.
- Configure TypeScript, formatting, linting, tests, environment validation, and Docker Compose.
- Add CI for install, lint, typecheck, tests, and builds.
- Exit: clean clone boots and CI passes.

## Phase 3 — Database, authentication, and authorization
- Implement schema and migrations.
- Add authentication, session handling, ownership guards, and audit events.
- Test cross-user access denial.
- Exit: every protected resource is tenant-isolated.

## Phase 4 — GitHub integration
- Implement OAuth / GitHub App connection using minimum permissions.
- List accessible repositories, branches, and commits.
- Retrieve bounded content only through validated repository identifiers.
- Exit: user can choose a commit without arbitrary URL access or write scopes.

## Phase 5 — Deterministic quality analysis engine
- Define normalized file and finding contracts.
- Implement supported JS/TS rules and metrics behind analyzer strategies.
- Add fixture-based tests, stable rule IDs, and analyzer versioning.
- Exit: same input and analyzer version produce repeatable output.

## Phase 6 — AI explanation and refactoring recommendations
- Build provider adapter, prompt templates, context minimization, redaction, timeouts, and structured output validation.
- Ground suggestions in deterministic findings and evidence.
- Make enrichment optional and clearly labelled.
- Exit: malformed or unavailable AI output cannot corrupt the deterministic report.

## Phase 7 — Job orchestration and analysis history
- Add queue dispatch, state transitions, idempotency, retries, cancellation, and progress persistence.
- Add history and run summaries.
- Exit: jobs recover safely from worker restarts and duplicate delivery.

## Phase 8 — Frontend reporting experience
- Build repository picker, commit selector, run progress, findings filters, detail view, and history.
- Include loading, empty, failure, and accessibility states.
- Exit: a user can complete the end-to-end workflow without developer tools.

## Phase 9 — Security, privacy, and quality hardening
- Threat-model GitHub tokens, repository content, prompt injection, AI output, tenant boundaries, and resource exhaustion.
- Add rate limits, quotas, retention/deletion behavior, dependency scanning, and integration tests.
- Exit: documented security checks pass and known limitations are visible.

## Phase 10 — Deployment and observability
- Deploy web, API, worker, database, and queue with environment separation.
- Add structured logs, metrics, tracing/correlation IDs, health checks, and alerts.
- Verify backups, migrations, rollback, and secret rotation procedures.
- Exit: staging deployment passes an end-to-end smoke test.

## Phase 11 — Release, presentation, and handover
- Prepare demo repositories and deterministic fixtures.
- Document setup, architecture, limitations, test evidence, and future work.
- Rehearse the workflow and explain design-pattern choices with concrete examples.
- Exit: reproducible demo and handover documentation are ready.

## Definition of done for every phase
- Requirements and acceptance criteria are met.
- Tests cover success, failure, and security-sensitive paths.
- Lint and typecheck pass; no unexplained build errors.
- Documentation and environment examples are updated.
- No secrets, tokens, or private repository content are committed.
- Changes are reviewed before merging.
