# Conchi app

Bare React Native app (New Architecture, Bridgeless) — the mobile interface to
Conchita, a self-hosted AI accounting agent (n8n + PostgreSQL + Google Drive).

- React Native 0.87.x, TypeScript strict, pnpm
- React Navigation, Zustand, MMKV / `expo-secure-store`
- Detox (Android), Docusaurus + Storybook for docs

Install, the pre-commit hook, CI/CD and the docs site are shared across the
monorepo — see the [root README](../../README.md).

## What is Conchi

Conchi is the mobile companion to **Conchita**, a personal AI accounting agent
that today runs entirely through a Telegram bot on top of a self-hosted n8n
workflow backend. Send Conchita a short message ("12€ coffee"), a photo of a
receipt, or a PDF invoice, and it extracts the amount, category, and date
automatically — storing the result and, for receipts/invoices, filing the
original in Google Drive. It also watches Gmail for invoices from known senders
and imports those automatically.

Conchi brings that same functionality — logging expenses, reviewing history, a
spending dashboard — to a native mobile UI, talking to the same n8n backend over
webhooks instead of Telegram. The Telegram bot keeps working in parallel; Conchi
is an additional interface, not a replacement.

## Prerequisites

On top of the [root prerequisites](../../README.md#prerequisites):

- Android Studio + an emulator/device for `pnpm android` and `pnpm test:e2e`
- JDK 17 for local Android builds (CI installs this itself)
- Android SDK configured — either `ANDROID_HOME` set, or an `android/local.properties`
  with `sdk.dir=/path/to/Android/sdk` (Android Studio sets this up for you the first
  time you open the `android/` folder in it). Without one of these, `./gradlew`
  fails immediately with `SDK location not found`; GitHub's own Actions runners ship
  an SDK preinstalled, so this only matters for local builds.

## Running the app

From `apps/conchi-app/`:

```bash
pnpm start          # Metro bundler
pnpm android         # build + run on a connected device/emulator
pnpm ios             # build + run on iOS simulator (not covered by CI — see below)
```

## Quality gates

From `apps/conchi-app/` (or from the repo root, which delegates here):

```bash
pnpm lint            # eslint .
pnpm typecheck       # tsc --noEmit
pnpm test:unit       # jest — unit tests in __tests__/ and next to their source
```

## Storybook

Published at **https://markuson.github.io/conchi/storybook/** (rebuilt on every push to `master`).

```bash
pnpm storybook              # dev server on http://localhost:7007 (web build, via react-native-web)
pnpm build-storybook        # static build → storybook-static/
```

The on-device Storybook UI (`@storybook/react-native`) is installed but **not wired
up yet** — `.storybook/main.cjs` only configures the web build that gets published
to GitHub Pages. See the comment at the top of that file for what's missing and why
(a Flow-syntax conflict between RN's on-device addons and the web bundler).

## End-to-end tests (Detox, Android only)

```bash
pnpm test:e2e
```

Targets an emulator named `conchi_e2e` (`e2e/detox.config.js`) and builds a debug
APK + test APK via Gradle first. No `.test.ts` files exist under `e2e/` yet — this
story only scaffolds the Detox config; actual specs land in a later story, and only
then does it make sense to wire this into CI.

Animations are meant to be disabled during Detox runs via a single flag —
`IS_DETOX` in `src/lib/constants.ts`, set from the `DETOX_TEST=true` env var Detox
injects (never read `process.env.DETOX_TEST` directly anywhere else).

## Project structure

```
src/
  navigation/     typed ROUTES + React Navigation setup — never use a route
                  name as a string literal, always import ROUTES
  screens/        top-level screens (one per route)
  features/       feature-owned Zustand slices + feature-local logic
  store/          index.ts re-exports feature slices only — no state of its own
  lib/
    types/        shared TypeScript contracts (Entry, Analytics, ...)
    storage/      MMKV + expo-secure-store wrappers
    constants.ts  cross-story compile-time flags (e.g. IS_DETOX)
  components/     shared UI — not allowed to import features/ or store/
                  directly (enforced by eslint's no-restricted-imports)
e2e/              Detox config (Android)
.storybook/       Storybook config (web build only, see above)
```
