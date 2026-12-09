## Conchi app

Bare React Native mobile app — mobile interface to Conchita. TypeScript 5.x strict, Zustand 5, MMKV, Reanimated, expo-notifications (FCM). Android first; iOS is a real target but not built or verified yet. Repo-wide policy, planning artifacts and CI live in the root `AGENTS.md`.

## Where things are

- All user-visible strings: `src/lib/i18n/locales/ca.ts` (source of truth); future languages add a sibling file with identical keys
- Paths in planning/implementation artifacts (`src/…`, `android/…`) are relative to this folder.

## Running and verifying

From this folder:

- `pnpm start` (Metro) · `pnpm android` · `pnpm lint` · `pnpm typecheck` · `pnpm test:unit`
- `cd android && ./gradlew assembleDebug` — local Android build; `deploy-app.yml` only builds after merge, so run this when touching native config or `node_modules` paths.
- Detox E2E runs on Android emulator `conchi_e2e` — start the emulator before running `pnpm test:e2e`.

## Conventions that differ from defaults

- **`components/` has no imports from `features/` or `store/`** — a component that needs store or API access gets a companion hook co-located in its feature folder instead.
- **`store/referenceData.ts`** is the only store-level slice with business data; `features/settings/` is the sole writer. All other features read from it.
- **All user-visible strings go through `t()` — no string literals in JSX.** Keys are English and namespaced (`home.header.total`, `entry.fab.write`); values are Catalan in V1. Enforced by `eslint-plugin-i18next` in the pre-commit hook. Conchi personality copy lives in the `conchi` namespace of the locale file, not in a separate constants file.
- **Icons: `@tabler/icons-react-native`, explicit named imports only** — never barrel imports (`import { IconHome } from '@tabler/icons-react-native'`, not `import * as Icons`).

## Known pitfalls

- **UX spec shows "Endpoint SSE" in Settings CONNEXIÓ** — superseded by the architecture (AD-15). Settings has exactly two fields: webhook base URL and auth secret. No SSE field.
- **`lib/fcm/` must not import from `features/`** — the FCM bridge is a typed event emitter only; feature callbacks register on it from the app shell (see AD-3).
- **Entries are never optimistic** — only confirmed FCM `round_trip_result` responses enter the entry list. Contexts use optimistic local update (MMKV + store); entries do not.
