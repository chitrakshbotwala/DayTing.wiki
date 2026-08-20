# Setup

## Prerequisites

| Tool | Version | Needed for |
| --- | --- | --- |
| Node | 20 or newer | API and packages |
| npm | 10 or newer | workspaces |
| Docker | any recent | local Postgres |
| JDK | 17 | Android client |
| Android Studio | Ladybug or newer | Android client |
| Gradle | 8.11+ | one-off, to generate the Android wrapper |

Postgres does not need to be installed on the host - it runs in Docker.

## 1. Install

```bash
git clone <repo-url> dayting
cd dayting
npm install
```

One `npm install` at the root covers every workspace. Do not run `npm install` inside
`apps/api` or `packages/*`; it will create a nested `node_modules` and duplicate type
packages, which is exactly the sort of thing that produces "two copies of the same
type are not assignable" errors.

## 2. Environment files

```bash
cp .env.example .env
cp apps/api/.env.example apps/api/.env
cp packages/db/.env.example packages/db/.env
```

- `.env` at the root is the shared reference and what `docker compose` reads.
- `apps/api/.env` is what the API reads at startup (`dotenv/config` in
  `src/index.ts`).
- `packages/db/.env` is what `drizzle-kit` and the seed script read.

`DATABASE_URL` in all three points at the local container by default. `JWT_SECRET`
can stay `replace-me` locally - nothing verifies tokens yet. `ALLOWED_EMAIL_DOMAINS`
must have at least one entry or the signup routes answer 500 on purpose.

## 3. Database

```bash
npm run db:up          # docker compose up -d postgres
npm run build:packages # dayting-shared and dayting-db must be built before the API
npm run db:migrate     # apply packages/db/drizzle/*.sql
npm run db:seed        # four users, one match, a short conversation
```

Check it:

```bash
npm run db:studio      # Drizzle Studio in the browser
```

`npm run db:reset` recreates the container **and deletes its volume** - every local
row goes with it. That is the intended move when a migration got half-applied.

While iterating on `packages/db/src/schema.ts`, `npm run db:push` applies the schema
without writing a migration. Generate one before you commit; CI fails if `schema.ts`
and `drizzle/` disagree. The reasoning is in [database.md](Database#migration-workflow).

## 4. API

```bash
npm run dev            # tsx watch, http://localhost:4000
```

```bash
curl http://localhost:4000/health
# {"success":true,"data":{"status":"ok",...},"error":null}

curl -i http://localhost:4000/v1/users/11111111-1111-4111-8111-111111111111 \
  -H 'x-user-id: 11111111-1111-4111-8111-111111111111'
# HTTP/1.1 501 Not Implemented
# {"success":false,"data":null,"error":{"code":"NOT_IMPLEMENTED",...}}
```

A `501` from a `/v1` route is the expected answer, not a broken install. `404` means
the path is wrong; `401` means `requireAuth` saw neither a bearer token nor
`x-user-id`.

The realtime gateway is on the same port at `/realtime`. It rejects a handshake
without `auth.token` and acknowledges every event with `NOT_IMPLEMENTED`.

## 5. Checks

```bash
npm run lint
npm run typecheck
npm test
```

`npm test` runs the unit tests always, and the database constraint tests in
`packages/db/src/schema.integration.test.ts` only when `DATABASE_URL` is set. To run
those:

```bash
npm run db:up
DATABASE_URL=postgresql://dayting:dayting@localhost:5432/dayting npm test
```

They insert and delete their own fixture rows (ids starting `aaaaaaaa-`), so they are
safe to run against a seeded local database. Do not point them at a shared one.

CI runs the same four commands plus `db:migrate`, `db:check` and the drift check
against a throwaway Postgres.

## 6. Android

```bash
cd android
gradle wrapper --gradle-version 8.11.1   # once; the wrapper is not committed
./gradlew :app:assembleDebug
```

Or open `android/` in Android Studio and let it sync. The emulator reaches an API on
the host at `10.0.2.2:4000`, which is what `API_BASE_URL` is set to; a physical device
needs the machine's LAN address. Details in [android/README.md](Android).

## Working on a module

1. Pick the folder: `apps/api/src/routes/<module>`.
2. Read its page in [docs/modules](Modules) and the tables it owns in
   [database.md](Database).
3. Replace `notImplemented(...)` with a handler. Keep the path and method - clients and
   docs already reference them.
4. Use `ok()` / `fail()` / `ApiError` from `dayting-shared`. Do not hand-build a
   response body.
5. Query through `dayting-db`. Do not construct a Postgres client.
6. If you need a schema change, that is a `packages/db` change with a generated
   migration and an update to `database.md` in the same PR.

## Troubleshooting

**`DATABASE_URL is not set`** - the env file for that workspace is missing.
`drizzle-kit` reads `packages/db/.env`, the API reads `apps/api/.env`.

**`ECONNREFUSED 127.0.0.1:5432`** - the container is not up. `npm run db:up`, then
`docker compose ps` to confirm the health check passed.

**Cannot find module `dayting-shared`** - run `npm run build:packages`. The API imports
built output from `dist`, not the packages' TypeScript sources.

**Types disagree between two copies of a package** - a nested `node_modules` appeared.
Delete it and run `npm install` from the root.

**A migration fails halfway** - locally, `npm run db:reset && npm run db:migrate`.
Against Neon, use a branch instead of repairing in place.
