# AI-Powered Code Review & Quality Analysis Platform

An evidence-first platform that analyzes GitHub repositories, reports deterministic code-quality findings, and uses AI to explain findings and suggest practical refactoring options.

> **Status:** Planning / documentation baseline. The implementation has not started.

## Project goals

- Connect a user's GitHub account with least-privilege, read-only access.
- Analyze selected commits without executing repository code.
- Produce repeatable metrics and rule-based findings.
- Add optional AI explanations grounded in analyzer evidence.
- Preserve analysis history and enforce strict per-user authorization.

## Proposed stack

| Area | Technology |
|---|---|
| Web | Next.js App Router, React, TypeScript |
| API | NestJS, TypeScript, REST / OpenAPI |
| Database | PostgreSQL + Prisma |
| Queue | Redis + BullMQ behind an application abstraction |
| Worker | Node.js |
| Source integration | GitHub App / OAuth adapter |
| AI | Provider-neutral adapter with structured output |
| Tests | Jest or Vitest, Supertest, Playwright |
| Local development | Docker Compose |
| CI | GitHub Actions |

## Repository structure

```text
apps/
  web/       # Next.js user interface
  api/       # NestJS HTTP API
  worker/    # asynchronous analysis worker
packages/
  shared/    # shared contracts and utilities
  config/    # shared lint / TypeScript configuration
docs/
  PROJECT_SCOPE.md
  ARCHITECTURE.md
  ROADMAP.md
  CONTRIBUTING.md
  ADRs/
```

## Documentation

- [Project scope](docs/PROJECT_SCOPE.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Implementation roadmap](docs/ROADMAP.md)
- [Contribution workflow](docs/CONTRIBUTING.md)

## Core safety principles

1. Repository content is untrusted input.
2. Never execute repository code, build scripts, package scripts, or dependency installers.
3. Use read-only GitHub permissions for the MVP.
4. Apply file-count, file-size, total-byte, token, time, and concurrency limits.
5. Redact likely secrets before logging or sending context to an AI provider.
6. Validate AI output against a strict schema and label it as AI-generated.
7. AI enrichment must never be required for deterministic analysis to complete.
8. Never automatically modify or push to a user's repository.

## Development status

The current baseline defines product scope and proposed architecture. The next milestone is to establish the monorepo, tooling, CI checks, and a minimal vertical slice. Do not represent planned capabilities as implemented.

## Getting started

Implementation setup instructions will be added in the foundation phase. Until then, review the scope and architecture documents before generating application code.

## License

To be decided before public release.
