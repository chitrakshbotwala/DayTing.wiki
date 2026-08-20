# admin

`apps/api/src/routes/admin` · prefix `/v1/admin`

Back office: who gets banned, what reports say, who is on which tier, and the fraud
signals worth looking at. It reads across every module and writes very little.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/users` | Search users |
| POST | `/users/:userId/ban` | Ban |
| DELETE | `/users/:userId/ban` | Lift a ban |
| GET | `/reports` | Report queue |
| GET | `/reports/:reportId` | One report |
| PATCH | `/reports/:reportId` | Resolve it |
| GET | `/subscriptions` | Subscription list |
| PATCH | `/users/:userId/subscription` | Override a tier |
| GET | `/analytics/summary` | Proxy a small set of Umami queries |
| GET | `/fraud/signals` | Fraud signals |
| POST | `/fraud/signals/:signalId/dismiss` | Dismiss one |

Every route sits behind `requireAdmin`, which currently returns `501` because role
claims do not exist. That is deliberate: refusing everything is safer than pretending
to authorise while auth is unwritten.

## Owns

Bans, reports and the audit trail of admin actions. None of it is modelled. Bans are
undecided between a status column on `users` and a separate table - the second is
better if we want to know who banned whom and why, which we probably do.

## Depends on

- Every table, read-only.
- moderation, for the scanning queue this module renders.
- Umami, for analytics.

## Analytics

Product analytics live in Umami and are queried through its API. There is no events
table in Postgres and we are not building one - the operational database should not
carry analytics write volume, and Umami already answers the questions we have. This
route exists so the admin UI has a single origin rather than credentials for Umami.

## Not implemented

All handlers, plus the role model that would make them safe to expose. Fraud detection
has no rules yet; the intended signals are duplicate accounts, mass liking and
mismatched college domains.
