# Repository Guidelines

## Project Structure & Module Organization
This repository currently ships without scaffolding so contributors can define modules narrowly; always place production code under `src/` with each domain in its own folder (e.g., `src/auth/`, `src/billing/`). Shared helpers belong in `src/lib/`, while UI assets such as icons and mock data go in `assets/`. Tests mirror runtime code inside `tests/<feature>` and long-form docs live in `docs/` (architecture notes, ADRs). A typical layout is:

```
src/
  auth/
  lib/
tests/
  auth/
assets/
docs/
```

Keep entry points minimal; `src/index.ts` should only wire modules together.

## Build, Test, and Development Commands
- `npm install`: install dependencies; rerun after locking changes.
- `npm run dev`: launch the local dev server with hot reload; uses `.env.local`.
- `npm run build`: produce the optimized bundle in `dist/`; fails on TypeScript errors.
- `npm test`: execute the Vitest suite headlessly; append `--watch` during feature work.
- `npm run lint`: run ESLint + Prettier checks; required before every PR.

## Coding Style & Naming Conventions
Write modern TypeScript, targeting ES2022 modules, using strict compiler flags. Prefer functional helpers but keep side effects corralled in services. Use 2-space indentation, trailing commas, and single quotes (enforced by Prettier). Exports should be PascalCase for components/classes, camelCase for functions/constants, and SCREAMING_SNAKE_CASE for env keys. Keep files under 300 lines; split when domain boundaries emerge.

## Testing Guidelines
Vitest powers both unit and integration coverage; colocate fixtures under `tests/<feature>/__data__`. Name test files `<unit>.spec.ts` and integration suites `<feature>.int.spec.ts`. Aim for 80% line and branch coverage per module (verify with `npm test -- --coverage`). Include regression tests for any bug fix and document edge cases inside the test body with inline comments.

## Commit & Pull Request Guidelines
Follow Conventional Commits (`feat(checkout): add promo validation`). Group logically complete changes; avoid mixing refactors and fixes. Every pull request should describe the problem, outline the solution, and link the relevant issue or task ID. Attach screenshots or CLI logs when the change affects UX or build tooling. Request review only after CI (lint + test) is green and add a short checklist confirming docs/tests were touched when applicable.

## Security & Configuration Tips
Never commit `.env*`; reference required keys in `config/example.env`. Prefer parameterized secrets via your process manager instead of hardcoding defaults. Validate all inputs at module boundaries and sanitize any data written to logs. Rotate credentials when handing off work between agents and remove unused API keys immediately.
