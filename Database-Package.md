# dayting-db

Drizzle schema, migrations and the Postgres client. This is the only package that
opens a database connection - everything else imports `db` (or `getDb()`) and the
table definitions from here.

```ts
import { db, users, eq } from 'dayting-db';

const [user] = await db.select().from(users).where(eq(users.id, userId)).limit(1);
```

## Files

| Path | What it is |
| --- | --- |
| `src/schema.ts` | Tables, enums, constraints, indexes. The source of truth |
| `src/relations.ts` | Drizzle relations, so `db.query.*.findMany({ with })` works |
| `src/client.ts` | Driver selection, `createDb`, `getDb`, the `db` proxy |
| `src/pairs.ts` | `canonicalPair` and match lookup predicates |
| `src/seed.ts` | Local fixture: four users, one match, a short conversation |
| `src/schema.integration.test.ts` | Asserts every constraint the schema relies on |
| `drizzle/` | Generated SQL migrations plus drizzle-kit's journal and snapshots |

## Two drivers, one client

`createDb()` reads `DATABASE_URL` and picks the driver from the host name:

- `*.neon.tech` → `@neondatabase/serverless` over HTTP. This is what staging and
  production use, and it is the only driver that works from a serverless runtime.
- anything else → `node-postgres` over TCP, for the local Docker container and CI.

`DB_DRIVER=neon-http|node-postgres` overrides the choice if you need it.

The exported type is the driver-agnostic `PgDatabase`, which deliberately does not
promise transactions: the Neon HTTP driver has none. Nothing in the codebase may
call `db.transaction()`, so a query that must be atomic has to be expressed as a
single statement (`insert ... on conflict`, `with ... returning`, and so on).

`db` is a Proxy that builds the connection on first property access, so importing
this package for types in a test that never touches Postgres does not require
`DATABASE_URL`.

## Local database

```bash
npm run db:up        # from the repo root: Postgres 16 in Docker
cp packages/db/.env.example packages/db/.env
npm run db:migrate
npm run db:seed
npm run db:studio    # browse it
```

`npm run db:reset` from the root deletes the container **and its volume**, which
throws away all local data. Use it when a migration got applied halfway and you want
a clean database rather than a repair.

## push vs generate

Both change the database; they differ in whether there is a record of the change.

**`npm run db:push`** diffs `src/schema.ts` against the live database and applies the
difference immediately. No file is written, so there is no history and no review.
That is fine right now: pre-launch, against your own local container or a Neon
development branch, where the fastest loop wins and losing data costs nothing.

**`npm run db:generate`** writes a numbered SQL file into `drizzle/` and updates the
journal. You read the SQL, commit it, and it is applied with `npm run db:migrate` -
in CI, and later in a deploy step. That is the mode to use as soon as anyone else
depends on the schema, because the diff is reviewable, ordered, and the same
statements run in every environment.

Rules we hold ourselves to:

1. `push` only against a local container or your own Neon dev branch. Never against
   shared staging, never against production.
2. Anything that reaches `main` has a generated migration. CI runs
   `db:generate` and fails if it produces a diff, so a schema change without a
   migration cannot merge.
3. Read the generated SQL before committing it. Drizzle infers renames as
   drop-plus-add unless you tell it otherwise, and a dropped column takes its data
   with it.
4. `npm run db:check` verifies the journal and snapshots are consistent - worth
   running after a merge that touched `drizzle/`.

## Connecting to Neon

1. Create a project at neon.tech. Pick the Postgres 16 region closest to your users.
2. In the Neon console open **Connection Details** and copy the **pooled**
   connection string (the host contains `-pooler`). It ends with `?sslmode=require`.
3. Put it in `packages/db/.env` as `DATABASE_URL`, and in the API's env as well.
4. Apply the schema:

       npm run db:migrate     # committed migrations, the normal path

5. For throwaway work, create a Neon **branch** off the main database and point
   `DATABASE_URL` at the branch. Branches are copy-on-write, so `db:push` against one
   is cheap and you can delete it afterwards.

`db:studio` works against Neon as well; it is the quickest way to confirm a
migration landed.

## Not in the schema yet

These are absences on purpose, not oversights:

- **No swipe history / dislikes table.** Only positive intent is stored, in `likes`.
  A dislike currently has nowhere to go, which means the API cannot hide someone you
  already passed on. Adding a `swipes` table (or a `direction` column on `likes`) is
  the fix; nobody has decided which, so `POST /v1/matching/dislikes` stays 501.
- **No reports table.** The fields a report needs - reason taxonomy, evidence,
  reporter visibility, resolution states - were not finalised, and guessing them
  would mean a migration to undo. Report triage in the admin module is stubbed.
- **No notifications or device_tokens table.** Same reason: channel preferences and
  retention were still open, so FCM tokens have nowhere to live and the in-app inbox
  is stubbed.
- **No photos table.** `profile-service` style photo records need an ordering column,
  a moderation state and a storage key; the moderation state depends on the
  classifier choice, which is open.
- **No education or occupation columns on `users`**, though the users module is meant
  to own them. They were not in the agreed table shape, so the two routes for them
  return 501.
- **No bans table or ban column.** Admin can't ban anyone until we decide between a
  status column on `users` and a separate table with an audit trail.

When any of these gets settled: add it to `src/schema.ts`, run `npm run db:generate`,
read the SQL, and update [docs/database.md](Database) in the same PR.
