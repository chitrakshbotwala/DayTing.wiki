# messaging

`apps/api/src/routes/messaging` · prefix `/v1/messaging`, plus `/realtime`

Conversation inside a match: history over HTTP, live updates over Socket.io, read
receipts and typing status.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/matches/:matchId/messages` | History, newest first, cursor paginated |
| POST | `/matches/:matchId/messages` | Send text |
| POST | `/matches/:matchId/media` | Send media (key from the profiles upload flow) |
| POST | `/matches/:matchId/read` | Mark messages read |
| GET | `/matches/:matchId/unread-count` | Badge count |

## Realtime events

Client → server: `match:join`, `match:leave`, `message:send`, `message:read`,
`typing:start`, `typing:stop`. Server → client: `message:created`, `message:read`,
`typing`, `error`. One room per match (`match:<matchId>`). Names are defined in
`apps/api/src/realtime/events.ts` and mirrored in the Android client.

## Owns

`messages`, fully modelled. `messages_content_present` means a message must have text
or media, and the two composite indexes match the only two ways it is read - history by
match newest-first, and unread counts by match.

## Depends on

- `matches` (read) to check the caller is a participant. Nothing in the schema enforces
  that, so the handler must.
- moderation, for scanning content before it is visible.
- notifications, for a push when the recipient is not connected.

## Design notes

History is HTTP and live updates are the socket, so a reconnecting client refetches
rather than replaying - a dropped socket cannot leave a gap in the transcript. The
tradeoffs behind Socket.io are in [architecture.md](Architecture#realtime-layer).

Read receipts are a boolean per message, not a per-conversation watermark. That makes
"mark this range read" several row updates; if that becomes a problem, a
`last_read_at` per participant is the alternative, and it is a schema change.

## Not implemented

Every handler, and every socket event acknowledges `NOT_IMPLEMENTED`. The gateway does
reject a handshake with no `auth.token`, but does not verify the token.
