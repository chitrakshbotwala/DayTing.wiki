# moderation

`apps/api/src/routes/moderation` · prefix `/v1/moderation`

Automated content checks, and the queue of things a check could not decide. Kept apart
from the admin module on purpose: admin is a person looking at a queue, moderation is
what fills it.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/scan/text` | Scan a bio or message. Content in, verdict out |
| POST | `/scan/image` | Scan a photo or media message |
| GET | `/queue` | Items awaiting a human |
| POST | `/queue/:itemId/decision` | Record a decision |

The scan routes are internal: profiles and messaging call them before content becomes
visible. The queue routes sit behind `requireAdmin`.

## Owns

The moderation queue and scan verdicts. Not modelled - the queue's shape depends on
what a verdict looks like, which depends on the classifier.

## Depends on

- A content classifier. Not chosen: the options are a hosted moderation API or a
  self-hosted model, and the tradeoff is cost per image against latency and data
  leaving our infrastructure. `MODERATION_PROVIDER` and `MODERATION_API_KEY` are
  placeholders for whichever it is.

## Called by

- profiles, before a photo goes live and for selfie verification.
- messaging, before a message is delivered.
- admin, which renders the queue.

## Not implemented

Everything, and no policy exists. What counts as a violation, what is auto-removed
versus queued, and what the user is told are all product decisions, not code ones - the
routes only fix the contract so profiles and messaging can be built against it.
