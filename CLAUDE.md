# CLAUDE.md

## Project

`@research-allies/next-auth-filemaker-idp` — Auth.js v5 Credentials provider for FileMaker Server IdP.

## Commands

- Build: `npm run build`
- Typecheck: `npm run typecheck`
- Test: `npm test`
- Test (single file): `npx vitest run __tests__/filename.test.ts`

## Conventions

- **Naming:** camelCase field names matching FM schema; singular table names (`user` not `users`)
- **Module system:** ESM-first (`"type": "module"`), dual CJS/ESM build via tsup
- **Server-only:** `loadConfigFromEnv()` must never be imported from client code
- **No FM tokens in JWT** — JWT contains identity and project assignments only (`projectId`, `projectName`, `roles`, `projectDatabase`)
- **No `status_bool`** exposed to the auth package (internal FM field)
- **Portal fields** use `TableName::fieldName` format (e.g., `project::projectName`)
- **Error classes:** Always extend `FileMakerIdPError` base class
- **Fire-and-forget:** `fmLogout` calls log warnings but never throw
- **Callbacks stay factories** (`createJwtCallback()`, `createSessionCallback()`), not plain functions, so options can be added later
- **`src/utils.ts` stays a separate module,** and `getFetch()` stays a helper; don't fold or inline them

## Architecture

The code is the source of truth: `src/types.ts` and `src/env.ts` define the config, field mapping and user types, and `src/callbacks.ts` the JWT and session shapes. `plans/ImplementationPlan.md` records the original design and its reasons; it does not cover `projectDatabase` (added in 0.4.0).
See `README.md` (from "Installation" on) for the consuming app integration guide.

## Key Decisions

- Data API only (no OData)
- Service account for profile/privilege queries — user token is discarded after validation
- `FM_IdP_TIMEOUT` default: 10000ms (AbortController on all fetch calls)
- Package published to GitHub Packages under `@research-allies` scope
