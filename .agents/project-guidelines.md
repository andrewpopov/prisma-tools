# prisma-tools project guidelines

`@andrewpopov/prisma-tools`: Prisma environment, schema and command wrapper utilities for apps running SQLite in development and PostgreSQL in production. Plain JavaScript (`src/index.js`, `src/cli.js`) with hand-written types in `src/index.d.ts`; there is no build step and no `dist/`. Entry points: `main` `src/index.js` and the `prisma-tools` bin (`src/cli.js`). Behaviour and exports: the README `## API`. Fleet-wide boundaries: `packages-meta`.

## Commands and gates

Run each through `lane run --repo prisma-tools --lane <lane> -- <cmd>` (`~/proj/CLAUDE.md`, *Tests and lanes*).

| Command | What it does |
|---|---|
| `npm test` | `vitest run` (`src/__tests__/index.test.ts`) |
| `npm run verify:types` | `tsc --noEmit -p tsconfig.types.json` (checks `src/index.d.ts` and `scripts/types-consumer.ts`) |
| `npm run verify:pack` | `scripts/verify-pack.mjs`: packs the tarball, installs it in a throwaway project, requires it |
| `npm run verify:bins` | `release-kit verify-bins` |
| `npm run verify` | verify:types, test, verify:pack, verify:bins, then `npm audit --omit=dev --audit-level=high` |
| `npm run release:check` / `release:hygiene` | release-kit gates (see `RELEASING.md`) |

`.githooks/pre-push` (enabled by `npm run hooks`) runs `npm install --prefer-offline`, fails if the lockfile moves, runs `deploy-kit verify-pins`, then `npm run verify`. `.github/workflows/ci.yml` runs test, verify:types, verify:pack, and `release:hygiene` against `origin/master` on pull requests. The default branch is `master`.

## Architecture rules

- `src/index.js` and `src/index.d.ts` change together: every runtime export needs a declaration, and `verify:types` fails on a mismatch with `scripts/types-consumer.ts`.
- The only runtime dependency is `dotenv`. Prisma is expected in the consuming project and is run through its local binary, falling back to `npx prisma`.
- Only `sqlite` and `postgresql` (alias `postgres`) are providers; anything else throws.
- An explicit but unrecognised mode or provider throws; it never falls back silently.
- Caller-provided environment variables are never overwritten by env files (`originalEnvKeys`).
- `migrate diff` and `db execute` never get an auto-appended `--schema` (README, Non-goals).
- Every spawned command is bounded by a timeout (`DEFAULT_COMMAND_TIMEOUT_MS`).

## Conventions

- A user-visible change adds a fragment under `.changes/unreleased/` (`RELEASING.md`).
- Every export is a compatibility commitment. Code standards: `agent_brain/knowledge/shared-package-standards.md`.

## Pointers

- `README.md` `## API`: every export; the other sections cover env rules, CLI use and non-goals.
- `packages-meta`: fleet architecture and composition rules.
