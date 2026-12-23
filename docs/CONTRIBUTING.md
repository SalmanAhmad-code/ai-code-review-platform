# Contributing

## Workflow

1. Create a focused issue or task with acceptance criteria.
2. Create a short-lived branch from `main` (for example, `feat/github-repository-picker`).
3. Keep changes scoped and preserve module boundaries.
4. Add or update tests for behavior and failure cases.
5. Run formatting, lint, typecheck, tests, and relevant builds.
6. Open a pull request with context, screenshots where relevant, test evidence, and known limitations.
7. Merge only after review and required CI checks pass.

## Engineering rules

- TypeScript strictness should remain enabled.
- Validate all external input at system boundaries.
- Keep GitHub and AI provider SDKs behind adapters.
- Keep deterministic analysis independent of AI enrichment.
- Never execute repository code or install dependencies from analyzed repositories.
- Never commit credentials, access tokens, private source fixtures, or real user data.
- Add an ADR when a decision materially changes architecture or operational behavior.
- Prefer small, testable changes over speculative abstractions.

## Commit messages

Use concise conventional-style messages, such as:
- `feat(api): add analysis run endpoint`
- `fix(worker): make job retries idempotent`
- `test(analyzer): cover nested callback rule`
- `docs: clarify GitHub permission requirements`

## Pull request checklist

- [ ] Scope and acceptance criteria are clear.
- [ ] Tests added or updated.
- [ ] Lint and typecheck pass.
- [ ] Relevant tests and builds pass.
- [ ] No secrets or private source content included.
- [ ] Security and authorization implications considered.
- [ ] Documentation and environment examples updated.
- [ ] Limitations and follow-up work documented.
