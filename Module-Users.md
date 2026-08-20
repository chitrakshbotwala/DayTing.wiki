# users

`apps/api/src/routes/users` · prefix `/v1/users`

The user record and what they are looking for. Everything here is a straight read or
write of two tables - no derived state, no fan-out.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/:userId` | The user record |
| PATCH | `/:userId` | Update name, age, bio, gender, location |
| PATCH | `/:userId/location` | Update location on its own (called more often) |
| GET | `/:userId/subscription` | Read `subscription_status` |
| GET | `/:userId/preferences` | The preferences row |
| PUT | `/:userId/preferences` | Replace it (1:1, so PUT not POST) |
| PATCH | `/:userId/preferences/interests` | Update the interests array alone |
| GET | `/:userId/education` | Blocked: no column yet |
| GET | `/:userId/occupation` | Blocked: no column yet |

## Owns

`users` and `preferences`. Both are fully modelled - see
[database.md](Database#tables).

## Depends on

Nothing. Other modules depend on it.

## Not implemented

All handlers. The tables and constraints are in place, so these are the cheapest
routes in the repo to make real.

`education` and `occupation` are part of this module's remit but have no columns. They
need a schema change first, and it is worth deciding at the same time whether they are
free text or a controlled list, because a controlled list means another table.

`subscription_status` is read-only here; nothing writes it except an admin override,
because there is no billing provider in the repo.

One thing to get right when implementing: `age` is an integer, not a birth date, so
nobody ages without an update. If that matters for the age-band filter, raise it -
it is a schema change, not a handler change.
