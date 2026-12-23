# Contributing Guidelines

Contributions, bug reports, and focused documentation improvements are welcome.

## Workflow

1. Fork the repository and create a branch from `main` using a descriptive name (`feat/...`, `fix/...`, `docs/...`, or `test/...`).
2. Keep changes small and focused on one logical outcome.
3. Follow Conventional Commits (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`).
4. Never commit secrets, API keys, `.env` files, personal phone numbers, or street addresses.
5. Add or update automated tests for behavioral changes.
6. Verify the build and full test suite pass locally before opening a pull request.

## Code Quality Gates

- All CI checks must pass green before merge.
- Avoid speculative abstractions without a second real caller.
- Prefer explicit errors (`RFC 7807 ProblemDetails` on HTTP APIs) over silent fallbacks.
