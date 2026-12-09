# 1. Use Biome for linting and formatting

- **Status:** Accepted
- **Date:** 2026-12-02

## Context

Sprint 0 planned ESLint + Prettier. The project uses TypeScript 7.0, the native compiler.
`typescript-eslint` (needed for ESLint to understand TypeScript) currently supports only
TypeScript < 6.1, or a 7.1 beta, because TypeScript 7 no longer ships the JavaScript API it depends on.

I discovered this when testing the setup before starting the task.

## Options considered

1. **Downgrade to TypeScript 6** so ESLint works: a step backwards just to fit a tool.
2. **oxlint + Prettier:** works, but two tools to configure.
3. **Biome:** a single tool for linting and formatting, independent of TypeScript's JS API.

## Decision

Use Biome (pinned to an exact version) for linting, formatting and import sorting.

## Consequences

- One config file (`biome.json`) and one command (`pnpm check`).
- Fewer type-aware lint rules than typescript-eslint; strict TypeScript settings cover much of that gap.
- Revisit when typescript-eslint supports stable TypeScript 7.
