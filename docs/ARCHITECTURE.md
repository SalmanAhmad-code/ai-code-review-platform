# Architecture — AI-Powered Code Review & Quality Analysis Platform

**Status:** Proposed architecture baseline  
**Style:** Modular monolith with a separately deployable asynchronous worker

## 1. Architectural principles

- Keep domain logic independent from web frameworks and provider SDKs.
- Prefer a modular monolith for the initial product; split services only when measured scale or team boundaries justify it.
- Keep deterministic analysis independent from AI enrichment.
- Make every external dependency replaceable behind an interface.
- Treat repository content and model output as untrusted.
- Make analysis jobs bounded, observable, retryable, and idempotent.

## 2. Proposed technology stack

- **Web:** Next.js App Router, React, TypeScript
- **API:** NestJS, TypeScript, REST, OpenAPI
- **Persistence:** PostgreSQL and Prisma
- **Queue:** Redis-backed queue such as BullMQ, hidden behind an application interface
- **Worker:** Node.js process with explicit resource limits
- **GitHub:** GitHub App or OAuth integration with read-only MVP permissions
- **AI:** provider-neutral adapter, configured through environment variables
- **Testing:** Jest or Vitest, Supertest, Playwright
- **Local environment:** Docker Compose
- **CI:** GitHub Actions

Exact package versions and provider choices should be recorded when implementation begins.

## 3. Logical components

1. **Web client:** authentication, repository selection, analysis progress, findings, and history.
2. **API:** authentication, authorization, validation, orchestration, and report read models.
3. **GitHub adapter:** repository / branch / commit metadata and bounded source retrieval.
4. **Analysis application service:** creates runs, enforces quotas, and coordinates job lifecycle.
5. **Worker:** retrieves approved content, invokes deterministic analyzers, optionally requests AI enrichment.
6. **Analysis engine:** language-specific strategies, rule registry, metrics, and finding normalization.
7. **AI gateway:** context minimization, secret redaction, prompt templates, timeouts, provider adapter, and schema validation.
8. **Persistence layer:** users, GitHub connections, analysis runs, findings, and audit events.
9. **Queue:** asynchronous dispatch, retry coordination, and back-pressure.

## 4. High-level data flow

1. User authenticates and authorizes the GitHub connection.
2. Web requests repositories; API checks the session and calls the GitHub adapter.
3. User selects a repository and commit; API verifies access and creates an `AnalysisRun`.
4. API enqueues a job and returns the run identifier.
5. Worker loads the run and retrieves bounded source content through the GitHub adapter.
6. Worker filters unsupported, binary, and oversized files; likely secrets are redacted.
7. Deterministic analyzers calculate metrics and findings.
8. AI gateway optionally explains selected findings using minimal evidence context.
9. AI response is schema-validated; deterministic results are persisted even if AI enrichment fails.
10. Run status is finalized and the web client displays the report and history.

## 5. Trust boundaries and safety controls

- Repository files, comments, README content, commit messages, and diffs are untrusted input.
- Never execute repository code, package scripts, build commands, or dependency installers.
- Never accept arbitrary clone URLs; use validated GitHub repository identifiers and API endpoints.
- Restrict GitHub access to read-only metadata/content permissions needed for analysis.
- Encrypt tokens at rest; redact secrets from logs and AI context.
- Apply file-count, file-size, total-byte, token, time, and concurrency limits.
- Treat LLM output as untrusted; validate it against a strict schema and safely render it.
- Enforce tenant isolation in every API query and service method.
- Do not expose private source content in application logs or analytics.

## 6. Core domain model

- **User**
- **GitHubConnection** (or GitHub App installation reference)
- **Repository** (provider identity and metadata; avoid duplicating unnecessary source)
- **AnalysisRun**
- **Finding**
- **AnalysisSummary**
- **AuditEvent**

Suggested `AnalysisRun` states:

`QUEUED → FETCHING → ANALYZING → ENRICHING → COMPLETED`

Terminal alternatives: `FAILED`, `CANCELLED`. Define legal transitions centrally and make retries idempotent.

Suggested finding fields: `id`, `analysisRunId`, `ruleId`, `severity`, `category`, `message`, `filePath`, `startLine`, `endLine`, `evidence`, `deterministicExplanation`, `aiRecommendation`, `analyzerVersion`.

## 7. Design patterns and where to use them

- **Strategy:** interchangeable language analyzers and quality rules.
- **Adapter:** GitHub API and AI provider integrations.
- **Repository:** persistence boundary for application/domain services where it adds testability.
- **Dependency Injection:** compose services and substitute test doubles.
- **State machine:** validate analysis lifecycle transitions.
- **Factory / Registry:** select analyzer implementations when runtime selection is required.

Do not add patterns solely to demonstrate pattern names. Each use should solve a real variation or testing problem.

## 8. API sketch

- `GET /health`
- `GET /github/repositories`
- `POST /github/connection` (or OAuth callback flow)
- `DELETE /github/connection`
- `GET /repositories/:id/branches`
- `POST /analysis-runs`
- `GET /analysis-runs`
- `GET /analysis-runs/:id`
- `GET /analysis-runs/:id/findings`
- `POST /analysis-runs/:id/cancel`

All user-resource endpoints require authentication and ownership checks. Final routes and request/response schemas must be standardized in OpenAPI before implementation.

## 9. Suggested monorepo layout

```text
apps/
  web/                 # Next.js UI
  api/                 # NestJS HTTP API
  worker/              # asynchronous analysis process
packages/
  shared/              # shared contracts and types
  config/              # shared tooling configuration
docs/
  PROJECT_SCOPE.md
  ARCHITECTURE.md
  ROADMAP.md
  CONTRIBUTING.md
  ADRs/
```

## 10. Deployment topology

```text
Browser
  |
  v
Web application -----> API -------> PostgreSQL
                         |
                         v
                       Queue -------> Worker -------> GitHub API
                                        |
                                        +-----------> AI provider (optional)
```

Keep database and queue private to application services where the hosting platform permits. The worker has no permission to write to user repositories.
