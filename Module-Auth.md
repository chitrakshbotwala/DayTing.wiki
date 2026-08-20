# auth

`apps/api/src/routes/auth` · prefix `/v1/auth`

Account creation and session issuing, restricted to college accounts. This is the
module that decides who gets in at all, so it is also where the domain allowlist and
the tighter rate limits live.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/signup` | Create an account from a college email address |
| POST | `/login` | Password login, returns access + refresh tokens |
| POST | `/logout` | Invalidate the refresh token |
| POST | `/refresh` | Exchange a refresh token for a new access token |
| GET | `/me` | The current session's user |
| POST | `/password/forgot` | Send a reset code (strict rate limit) |
| POST | `/password/reset` | Consume the code, set a new password |
| POST | `/otp/request` | Send a verification code (strict rate limit) |
| POST | `/otp/verify` | Consume the code |
| GET | `/social/:provider/start` | Redirect into the provider |
| POST | `/social/:provider/callback` | Exchange the provider code for a session |

## Owns

Credentials, refresh tokens, OTP state. None of it is modelled yet - there is no
`credentials` or `sessions` table, which is the first thing to design here. `users`
belongs to the users module; auth creates the row and then stays out of it.

## Depends on

- `users` for the row it creates at signup.
- notifications for OTP delivery and security alerts.
- `ALLOWED_EMAIL_DOMAINS` config, applied by `middleware/college-domain.ts`.

## Implemented

`collegeEmailOnly` is real: it checks the address shape and matches the domain (or a
subdomain) against `ALLOWED_EMAIL_DOMAINS`, and answers 500 if the allowlist is empty
rather than letting everyone in. It proves nothing about ownership of the address -
that is the OTP or OAuth step.

## Not implemented

Everything else, including token issuing and verification. `requireAuth` in
`middleware/auth.ts` trusts `x-user-id` and verifies no signature, so **no route in
the API is protected today**. Closing that is this module's first job, and it is a
launch blocker.

Open: which providers (Google Workspace, Microsoft Entra, both), whether OTP goes by
email or SMS, and whether passwords exist at all if social login covers every campus.
