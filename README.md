# Conchi

Monorepo for **Conchi**, the mobile interface to Conchita — a personal AI
accounting agent. Send Conchita a short message ("12€ coffee"), a photo of a
receipt, or a PDF invoice, and it extracts the amount, category, and date
automatically.

📚 **[Docs site](https://markuson.github.io/conchi/)** · **[Storybook](https://markuson.github.io/conchi/storybook/)**

## Layout

```
apps/
  conchi-app/     Bare React Native app (Android first, iOS later) — see its README
docs/             Docusaurus site (+ the app's Storybook, merged in at deploy time)
patches/          pnpm patches applied workspace-wide (see pnpm-workspace.yaml)
_bmad/            BMad method install — one for the whole product
_bmad-output/     Planning and implementation artifacts for every app
.github/          CI/CD workflows
```

Today the app talks to a self-hosted n8n workflow backend over webhooks. A
Python backend replacing n8n is planned and will land as `apps/conchi-backend/`.

## Prerequisites

- Node `>= 22.11.0`
- pnpm `12.x` (`packageManager` in `package.json` pins `pnpm@12.18.0` — `corepack enable` will pick it up automatically)
- App-specific toolchains (Android SDK, JDK…) are listed in
  [`apps/conchi-app/README.md`](apps/conchi-app/README.md)

## Install

```bash
pnpm install
```

This installs every JS package in one go — it's a pnpm workspace
(`pnpm-workspace.yaml` lists `.`, `apps/*` and `docs`). Don't run `npm` or
`yarn` anywhere in this repo; every script, CI step, and doc assumes pnpm.

> **Why `nodeLinker: hoisted`?** `pnpm-workspace.yaml` sets this explicitly. React
> Native's Gradle build does `includeBuild(".../node_modules/@react-native/gradle-plugin")`,
> which needs that package physically present at the top level of `node_modules`.
> Under pnpm's default (strict, symlinked) layout it isn't — it's a transitive
> dependency of `react-native` and never gets hoisted there. `hoisted` switches the
> whole workspace to npm/yarn-classic-style flat `node_modules`, all of it at the
> **repo root**, so the app's Gradle settings, `android/app/build.gradle` and
> `metro.config.js` all point two levels up from `apps/conchi-app/`. Don't revert
> this without solving that problem another way.

## Quality gates

Run from the repo root; each delegates to the app with `pnpm --filter`:

```bash
pnpm lint            # eslint
pnpm typecheck       # tsc --noEmit
pnpm test:unit       # jest
pnpm build-storybook # static Storybook build
```

## Docusaurus (docs site)

Published at **https://markuson.github.io/conchi/** (rebuilt on every push to `master`).

```bash
cd docs
pnpm start           # dev server, live reload
pnpm build           # static build → docs/build/
pnpm serve           # serve the built output locally
```

In CI, the app's Storybook static build gets merged into `docs/build/storybook/`
before the whole thing deploys to GitHub Pages as one site — see `deploy-docs.yml`.

## Husky (pre-commit hook)

`pnpm install` runs `prepare: husky` at the repo root, which activates the hook
in `.husky/pre-commit`:

```sh
pnpm lint && pnpm typecheck
```

Every commit is blocked unless both pass. Deliberately **not** running here:
unit tests (slow enough to be annoying per-commit — CI is the real gate for those)
and lint-staged/partial linting (the hook lints the whole project, not just staged
files — acceptable for a solo-dev repo at this size).

If a commit ever needs to bypass this (it shouldn't, normally), that's
`git commit --no-verify` — but if lint or typecheck are failing, fix them; don't
reach for that flag as a shortcut.

## CI/CD — three GitHub Actions workflows

All three use `pnpm/action-setup@v4`, which reads the pnpm version from
`packageManager`, and `pnpm install --frozen-lockfile`.

### `pr-gate.yml` — on every PR to `main`/`master`

Required check before merge. Runs, in order: lint → typecheck → unit tests →
Docusaurus build → Storybook build → a check that the Storybook build actually
produced output. The docs/Storybook build steps exist specifically so a broken
`docusaurus.config.js` or `.storybook/main.cjs` fails the PR instead of only
surfacing after merge.

### `deploy-app.yml` — on push to `main`/`master`, app changes only

Builds a signed Android release APK and distributes it via Firebase App
Distribution to an invite-only `testers` group — **never** attached to a GitHub
Release. A `paths` filter limits it to changes under `apps/conchi-app/` (plus the
shared pnpm/workspace files the build depends on), so docs or backend commits
don't ship a new APK. Needs these repo secrets: `RELEASE_KEYSTORE_BASE64`,
`GOOGLE_SERVICES_JSON_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`,
`ANDROID_KEY_PASSWORD`, `FIREBASE_SERVICE_ACCOUNT`. All decoded secret files are
removed from disk in an `if: always()` cleanup step, including on a failed build.

There's no iOS build in CI yet (deferred to a later milestone).

### `deploy-docs.yml` — on push to `main`/`master`

Builds Docusaurus, builds the app's Storybook, merges the Storybook output into
`docs/build/storybook/`, and deploys the combined site to GitHub Pages.

## Full local pipeline

To reproduce everything CI runs, end to end:

```bash
pnpm install
pnpm lint && pnpm typecheck && pnpm test:unit
(cd docs && pnpm build)
pnpm build-storybook
```

## Where to find the "why"

This README is deliberately just the how-to. For the reasoning behind specific
decisions — why `nodeLinker: hoisted`, why Storybook only builds for web so far,
what's intentionally left unfinished and why — see
[`_bmad-output/implementation-artifacts/spec-1-1-project-skeleton-ci-cd.md`](_bmad-output/implementation-artifacts/spec-1-1-project-skeleton-ci-cd.md)
(its Spec Change Log walks through every bug found and fixed while building this
skeleton) and
[`_bmad-output/implementation-artifacts/deferred-work.md`](_bmad-output/implementation-artifacts/deferred-work.md)
(known gaps that are deliberate, not forgotten).
