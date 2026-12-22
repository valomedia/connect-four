# AGENTS.md – Connect Four

## Project
- This repository is a small Vite,
  React,
  and TypeScript implementation of the Connect Four game.
- It uses ES modules (`"type": "module"`) and npm lockfile-based dependency management.

## Commands
- `npm ci --include=dev` - install dependencies from `package-lock.json`,
  including lint,
  test,
  and build tooling in shells where `NODE_ENV=production`.
- `npm run dev` - start the Vite development server.
- `NODE_ENV=test npm run test` - run the Vitest test suite once.
- `npm run test:integration` - run the Playwright browser integration tests.
- `npm run lint` - run ESLint and check that API documentation is up to date.
- `npm run docs` - validate doc-comments and regenerate `docs/api/` with TypeDoc.
- `npm run docs:check` - generate TypeDoc output in a temporary directory and compare it with `docs/api/`,
  failing for missing, outdated, or extra pages without modifying the working tree or Git index.
- `npm run build` - run TypeScript project builds and create the Vite production build.
- `npm run preview` - preview the built Vite app locally after a build.

## Structure
- `src/main.tsx` - React entry point that mounts `<App />`.
- `src/App.tsx` - top-level game page and board container.
- `src/components/Board.tsx` - game board state,
  turn handling,
  win detection,
  and reset behavior.
- `src/components/Square.tsx` - individual board square button.
- `src/components/*.test.tsx` - colocated React Testing Library and Vitest tests.
- `src/test/setup.ts` - shared Vitest setup for cleanup and jest-dom matchers.
- `tests/integration/*.spec.ts` - Playwright browser integration tests.
- `public/` - static assets served by Vite.

## Working rules
- Preserve the existing copyright headers when editing source,
  test,
  config,
  or stylesheet files that already have them.
- Keep component styles colocated with their component CSS files.
- Internal React component imports in this codebase use explicit `.tsx` extensions.
- Prefer function declarations for React components and local helpers,
  matching the existing component style.
- Do not hand-edit generated build output such as `dist/` or generated API docs in `docs/api/`.
- `npm ci --include=dev` configures Git's `core.hooksPath` as `.githooks` through `prepare`.
  The hook generates `docs/api/` from an isolated snapshot of the commit's index,
  using installed dependencies, and stages only those docs.
  Unstaged and untracked inputs are left alone.
  The docs working copy is refreshed only if it has no local edits or untracked files.
- TypeDoc validates doc-comments for its default set of required declarations.
  `typedoc.json` excludes the mounting entry point and tests.

## Releases
- `.github/workflows/cd.yml` calls the shared `sematic-release.yml` workflow
  (the upstream filename intentionally has that spelling).
  Its locked tooling owns release rules;
  caller-side semantic-release configuration and `package.json` versions are not used.
- Keep build-asset uploads disabled unless the selected baseline release has both required archives.
  The `v1.0.0` baseline is source-only.
- `docs/release-migration.md` records the historical tag replacements,
  including the reassigned `v0.1.0` tag.
  Do not restore superseded tags from an old clone.

## Testing
- Run `NODE_ENV=test npm run test` for component and game behavior changes.
- Run `npm run test:integration` for end-to-end browser coverage.
- Run `npm run lint` for TypeScript,
  React,
  hook rule checks,
  and API documentation validation.
  CI uses this same command;
  run `npm run docs` and include the regenerated docs in your commit if the comparison fails.
- Run `npm run build` when changes affect TypeScript types,
  Vite config,
  public assets,
  or production build behavior.
