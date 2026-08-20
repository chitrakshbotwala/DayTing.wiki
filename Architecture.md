# Architecture

## Shape

One API process, one database, one client. The API is internally split into modules -
a folder under `apps/api/src/routes`, one owner each - and everything shared sits in
two packages:

    apps/api                HTTP + Socket.io. Express, one router per module
    packages/db             the only Postgres connection in the repo
    packages/shared         enums, response envelope, error codes, header names
    android                 Kotlin/Compose client

Why one process rather than eight services: the modules share one database and one
auth context, the team is small, and a network hop between "like a user" and "create a
match" would buy nothing but latency and partial failures. The module layout is still
strict, so if one part later needs its own deploy - the realtime layer is the likely
first candidate - it can be lifted out without changing a single client-visible path.
That is why route prefixes live in the router mount (`apiRouter.use('/matching', ...)`)
and never inside handlers.

```mermaid
flowchart LR
    client["Android client"]

    subgraph process["dayting-api :4000"]
        direction TB
        pipeline["requestId → helmet → json → pino → rateLimit"]
        router["/v1 router"]
        socket["Socket.io /realtime"]
        handlers["module routers"]
    end

    shared["dayting-shared<br/>enums · envelope · error codes"]
    dbpkg["dayting-db<br/>schema · client · pair helpers"]
    pg[("Postgres<br/>Neon (remote) or Docker (local)")]
    r2["Cloudflare R2"]
    fcm["FCM"]
    umami["Umami"]

    client -->|REST| pipeline --> router --> handlers
    client <-->|WebSocket| socket
    handlers --> dbpkg --> pg
    socket --> dbpkg
    handlers --- shared
    socket --- shared
    handlers --> r2
    handlers --> fcm
    handlers --> umami
```

## Module boundaries

Each module owns its tables. Reads across a boundary go through the owning module's
code, not by reaching into someone else's tables from a handler.

| Module | Owns | Reads | Calls |
| --- | --- | --- | --- |
| auth | credentials, sessions, OTP state (none of it modelled yet) | `users` | notifications (OTP, security alerts) |
| users | `users`, `preferences` | - | - |
| profiles | photos (not modelled yet) | `users` | R2/Supabase, moderation |
| matching | `likes`, `matches` | `users`, `preferences` | notifications (new match, new like) |
| messaging | `messages` | `matches` | moderation, notifications |
| notifications | device tokens, notification log (not modelled yet) | `users` | FCM, SMTP, SMS |
| admin | bans, reports (not modelled yet) | everything, read-only | moderation, Umami |
| moderation | moderation queue (not modelled yet) | - | classifier (not chosen) |

Two rules keep this honest:

1. Only `dayting-db` connects to Postgres. A handler that wants a query imports the
   table definitions; it never constructs a client.
2. Only `dayting-shared` defines a value that crosses a boundary. The Postgres enums
   are built from those arrays, so "premium_plus" cannot become "premiumPlus" in one
   module.

## Request flow: two users match

`POST /v1/matching/likes` from Ben, who Aisha already liked.

```mermaid
sequenceDiagram
    participant Ben as Android (Ben)
    participant API as dayting-api
    participant DB as Postgres
    participant N as notifications module
    participant FCM
    participant Aisha as Android (Aisha)

    Ben->>API: POST /v1/matching/likes { userId: aisha }
    API->>API: requireAuth, validate body
    API->>DB: insert into likes (ben, aisha) on conflict do nothing
    API->>DB: select from likes where (aisha, ben)
    DB-->>API: row exists → reciprocal
    API->>DB: insert into matches (canonicalPair(ben, aisha), status matched)
    Note over API,DB: the ordered-pair check means a duplicate<br/>insert conflicts instead of creating a second match
    API-->>Ben: 201 { success: true, data: { match } }
    API->>N: trigger new_match for both users
    N->>FCM: push to Aisha's devices
    FCM-->>Aisha: "You matched with Ben"
    Aisha->>API: connect /realtime, match:join
```

Failure modes this shape has to handle, and how:

- **Duplicate like.** `likes_pair_unique` rejects it. The handler maps the violation
  to `409 CONFLICT` rather than creating a second row.
- **Both users like at the same moment.** Both requests find the other's like and both
  try to insert the match. `matches_pair_unique` lets exactly one win; the loser
  treats the conflict as success and returns the existing match.
- **No transaction.** The Neon HTTP driver has none, so the like and the match are two
  statements. If the process dies between them, the like survives without a match and
  the next like attempt from either side re-derives it - which is why the reciprocity
  check runs on every like rather than only on the first.
- **Notification fails.** The match is already committed; the trigger is fire and
  forget. A missed push must never fail the like.

## Request flow: sending a message with a photo

```mermaid
sequenceDiagram
    participant App as Android
    participant API as dayting-api
    participant R2 as Cloudflare R2
    participant Mod as moderation module
    participant DB as Postgres

    App->>API: POST /v1/profiles/:userId/photos/upload-url
    API-->>App: { uploadUrl, key }
    App->>R2: PUT the compressed image directly
    App->>API: POST /v1/messaging/matches/:matchId/media { key }
    API->>Mod: scan image
    Mod-->>API: verdict
    API->>DB: insert into messages (match_id, sender_id, media_url)
    API-->>App: 201 { success: true, data: { message } }
    API->>API: emit message:created to room match:<matchId>
```

The upload never passes through the API: it hands out a signed URL and records the key
afterwards. That keeps a 10MB body out of the Node process and off the API's rate
limiter, and it means media works the same way for profile photos and chat.

## Realtime layer

Socket.io, mounted on the API's own port at `/realtime`.

The three options and what they cost:

- **Raw WebSockets** - smallest dependency, but reconnect, heartbeats, per-match
  fan-out and message acks are all ours to write and get wrong.
- **Firebase (Realtime Database or Firestore)** - no server to run, but chat data ends
  up outside Neon. Read receipts, moderation and "delete this user's data" would then
  span two stores with no join between them, and the client talks to two backends with
  two auth models.
- **Socket.io** - rooms, acks and reconnect handled, plain WebSocket transport
  underneath, one place to check auth. The cost is a heavier dependency and, once the
  API runs on more than one instance, the need for an adapter with a shared backend
  (there is no Redis yet - see the README's out-of-scope list).

We took Socket.io because chat state stays in Postgres next to matches and messages,
which is the thing that makes read receipts and moderation straightforward.

Layout: one room per match (`match:<matchId>`), history over HTTP, live updates over
the socket. A reconnecting client refetches history rather than replaying events, so a
dropped socket can never produce a gap in the transcript.

Event names live in `apps/api/src/realtime/events.ts` and are mirrored in
`android/app/src/main/kotlin/io/dayting/app/core/RealtimeEvents.kt`.

## Cross-cutting middleware

In order, from `apps/api/src/app.ts`:

1. `requestId` - reuses an inbound `x-request-id` (bounded at 64 chars) or mints a
   uuid, echoes it on the response, attaches it to every log line.
2. `helmet` - default security headers.
3. `express.json` with a 1MB cap.
4. `pino-http` - structured logs, `authorization` and `cookie` redacted, `/health`
   excluded from access logging.
5. Rate limiting - 120 requests/minute per IP by default, in-process. Routes that send
   codes or emails use `strictRateLimit()` at 5/minute.
6. Module routers under `/v1`.
7. `notFoundHandler`, then `errorHandler` - both emit the standard envelope.

Auth is scaffolding: `requireAuth` fails a request with no bearer token and no
`x-user-id`, and otherwise trusts the header. It verifies nothing. `requireAdmin`
returns `501` because role claims are not defined. Nothing behind either is protected
today; treat that as a launch blocker, not a detail.

## Environments

| | Local | CI | Staging / production |
| --- | --- | --- | --- |
| Postgres | Docker `postgres:16-alpine` | Docker service container | Neon |
| Driver | node-postgres | node-postgres | `@neondatabase/serverless` |
| Schema applied by | `db:migrate` (or `db:push` while iterating) | `db:migrate` | `db:migrate` |
| API | `npm run dev` on the host | not started | not decided |

The driver switch is automatic - `packages/db/src/client.ts` reads the host name out of
`DATABASE_URL`. This is what makes it possible to test schema changes on a real
Postgres before anything touches Neon.

## Open decisions

- Hosting for the API, and therefore whether a container image is built here.
- Email and SMS providers; FCM is settled for push.
- Content classifier for moderation.
- Whether dislikes need to persist, which decides one table.
- Reports, notifications, photos and bans tables - see docs/database.md.
- A shared store for rate limiting and Socket.io once there is more than one instance.
