# DayTing

DayTing is a dating app for college students: you sign up with a college email
address, set what you are looking for, swipe through people from your campus, and
chat once both sides have liked each other. Sign-up is restricted to an allowlist of
college email domains, so the pool stays students only.

Code lives in [chitrakshbotwala/DayTing](https://github.com/chitrakshbotwala/DayTing).
These pages mirror the `docs/` folder in the repository; the repository is the source
of truth, so edit there and the change is copied here.

## Start here

| Page | What it covers |
| --- | --- |
| [Setup](Setup) | Getting a machine running, service by service |
| [Architecture](Architecture) | Detailed HLD, request flows, module boundaries, realtime layer |
| [Database](Database) | Schema reference, ERD, migration workflow, what is missing and why |
| [Database-Package](Database-Package) | `dayting-db`: client, drivers, push vs generate, connecting to Neon |
| [API-Conventions](API-Conventions) | Response envelope, error codes, naming, headers, versioning |
| [Modules](Modules) | One page per API module |
| [Android](Android) | Kotlin/Compose client scaffolding |

## State of the repository

The database layer is finished and in use. The API is a skeleton: routes, middleware,
module boundaries and the Socket.io gateway exist, and handlers return
`501 NOT_IMPLEMENTED` until each module owner fills them in. The Android client is
navigation plus empty screens.

Fully implemented: `packages/db` (five tables, enums, constraints, indexes, generated
migration, driver-selecting client, pair helpers, seed, constraint tests),
`packages/shared` (enums, envelope, error codes), local Postgres in Docker, and CI that
applies migrations to a throwaway database and fails on schema drift.

Not implemented: every `/v1` handler, token verification (nothing is actually
protected yet), message delivery, media storage adapters, notification delivery,
moderation scanning, fraud rules, and the Android UI.
