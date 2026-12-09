## Conchi

Monorepo for Conchi — mobile interface to Conchita, a self-hosted AI accounting agent (n8n + PostgreSQL + Google Drive today; a Python backend replacing n8n is planned). pnpm 12.x workspace for JS; one BMad install for the whole product. Planning artifacts in `_bmad-output/planning-artifacts/`; read the architecture spine before touching any source.

- `apps/conchi-app/` — bare React Native app; its own `AGENTS.md` holds app conventions and pitfalls.
- `docs/` — Docusaurus site (the app's Storybook is merged in at deploy time).
- `apps/conchi-backend/` — not created yet; lands with its first story once the backend brief and architecture exist.

## Policy

- Never push directly to main — PRs only.
- Never commit secrets, `.env` files, or real VPS URLs. Webhook secret lives in `expo-secure-store` only — never MMKV, never committed.
- Never attach APKs to GitHub Releases — deploy to Firebase App Distribution only.
- Never use npm or yarn — pnpm is the sole package manager in scripts, CI, and documentation.
- All UI copy in Catalan (V1); Spanish never appears anywhere in the app.
- GitHub Actions Secrets hold all server-side credentials; none in workflow YAML.

## Where things are

- Architecture spine (read before writing source): `_bmad-output/planning-artifacts/architecture/architecture-conchi-2026-08-23/ARCHITECTURE-SPINE.md`
- UX spec: `_bmad-output/planning-artifacts/ux-designs/ux-conchi-2026-08-22/EXPERIENCE.md`
- Epics and stories: `_bmad-output/planning-artifacts/epics.md`
- **Source paths in planning and implementation artifacts (`src/…`, `android/…`, `e2e/…`) predate the monorepo and are relative to `apps/conchi-app/`.** Historical specs are not rewritten.
- CI: `.github/workflows/` — `pr-gate.yml` (lint + typecheck + unit tests + docs and Storybook builds), `deploy-app.yml` (Firebase App Distribution, app changes only), `deploy-docs.yml` (GitHub Pages)

## Running and verifying

From the repo root (scripts delegate to the app with `pnpm --filter conchi-app`):

- `pnpm install` — whole workspace; dependencies are hoisted to the root `node_modules` (`nodeLinker: hoisted`).
- `pnpm lint` · `pnpm typecheck` · `pnpm test:unit` · `pnpm build-storybook`
- `(cd docs && pnpm build)` — docs site.
- The pre-commit hook runs `pnpm lint && pnpm typecheck`. CI runs typecheck separately from the test script; both must pass on every PR.
- After moving files or changing imports, run `pnpm lint` before committing.

App-only commands (Android build, Detox, Metro) are in `apps/conchi-app/AGENTS.md`.

## Conventions that differ from defaults

- **Branch naming:** `story/N.M-short-slug` for story work · `fix/short-slug` for bug fixes · `dev/short-slug` for quick experiments.
- **PR title:** `[conchi] Clear concise description`.
- **Shared pnpm config stays at the root:** `packageManager`, `patchedDependencies` (with `patches/`), `allowBuilds` and `nodeLinker` live in the root `package.json`/`pnpm-workspace.yaml`; app packages never declare them.
- **Paths into `node_modules` from the app point at the repo root** (`../../../node_modules` from `android/`, `../../../../node_modules` from `android/app/`, `monorepoRoot` in `metro.config.js`) — never at an app-local `node_modules`, which doesn't exist under hoisting.

## Known pitfalls

- **No staging instance — all submissions hit the live `contable` DB.** Prefix the `description` field of every test entry with `TEST`. At the end of any session that submitted test data, list all submitted entries so Marc can clean them up manually.
- **`.gitignore` patterns with a slash in the middle are anchored to the file that declares them** — app paths (`android/app/release.keystore`, `android/**/google-services.json`…) belong in `apps/conchi-app/.gitignore`, not the root one. A misplaced pattern silently stops ignoring secrets.
