# notifications

`apps/api/src/routes/notifications` · prefix `/v1/notifications`

The one place that talks to FCM, SMTP and the SMS provider. Other modules post a
trigger instead of holding provider credentials themselves.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/devices` | Register an FCM device token |
| DELETE | `/devices/:deviceId` | Unregister one |
| POST | `/triggers/new-match` | Both users matched |
| POST | `/triggers/new-like` | Someone liked you |
| POST | `/triggers/subscription-renewal` | Renewal due or processed |
| POST | `/triggers/security-alert` | New login, password change, suspicious activity |
| GET | `/preferences` | Per-channel opt-ins |
| PUT | `/preferences` | Update them |
| GET | `/inbox` | In-app notifications |
| POST | `/inbox/:notificationId/read` | Mark one read |

Trigger routes are internal - they are not meant to be reachable from the client. There
is no network boundary enforcing that yet, which is worth fixing when auth lands.

## Owns

Device tokens, the notification log and per-channel preferences. None of it is
modelled: channel preferences and retention were still open when the schema was agreed,
so there is no `device_tokens` and no `notifications` table.

## Depends on

- `users` (read) for the recipient.
- FCM for push. Email and SMS providers are not chosen.

## Design notes

The trigger list comes from `NOTIFICATION_TYPES` in `dayting-shared`, and the routes are
generated from it, so a caller cannot invent a type string and a new type cannot be
added on one side only.

Delivery must be fire and forget from the caller's point of view: a failed push can
never fail the like or the match that caused it.

## Not implemented

Everything. Channel selection, retries, quiet hours and de-duplication are all
undesigned, and they are the parts most likely to need a table.
