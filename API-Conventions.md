# API conventions

Everything under `/v1` follows these. They are enforced by code where possible:
the envelope helpers and error class live in `packages/shared`, and the stub handler
uses them too, so a skeleton route already answers in the right shape.

## Response envelope

Every response - success, failure, stub - has the same three keys.

Success:

```json
{ "success": true, "data": { "id": "..." }, "error": null }
```

Failure:

```json
{ "success": false, "data": null, "error": { "code": "NOT_FOUND", "message": "User not found" } }
```

Build them with the helpers, never by hand:

```ts
import { ok, fail, ApiError, ERROR_CODES } from 'dayting-shared';

res.json(ok({ user }));
res.status(404).json(fail(ERROR_CODES.NOT_FOUND, 'User not found'));
throw new ApiError(ERROR_CODES.CONFLICT, 'Already liked');  // handled centrally
```

`data` is an object, never a bare array - a list goes under a key so the payload can
grow without breaking clients. Paginated lists use the `Paginated<T>` shape:
`{ items: [...], nextCursor: "..." | null }`.

## Errors

Throwing `ApiError` is the normal path: `errorHandler` turns it into the envelope with
the right status. Anything else that escapes a handler is logged with its request id
and returned as `INTERNAL` / 500, with no detail leaked.

| Code | Status | When |
| --- | --- | --- |
| `VALIDATION_FAILED` | 400 | Bad or missing input. `details` may carry field errors |
| `UNAUTHENTICATED` | 401 | No token, bad token, expired token |
| `FORBIDDEN` | 403 | Authenticated but not allowed |
| `NOT_FOUND` | 404 | No such resource, and no route matched |
| `CONFLICT` | 409 | Unique constraint hit: duplicate like, existing match |
| `RATE_LIMITED` | 429 | Limiter tripped |
| `NOT_IMPLEMENTED` | 501 | Route exists, logic does not. Every stub returns this |
| `INTERNAL` | 500 | Anything unhandled |

`error.details` is optional and free-form. Do not put database messages in it.

## Naming

| Thing | Convention | Example |
| --- | --- | --- |
| URL path segments | lowercase, hyphenated, plural collections | `/v1/matching/super-likes` |
| Path parameters | camelCase | `/v1/messaging/matches/:matchId/messages` |
| Query parameters | camelCase | `?minAge=20&nextCursor=...` |
| JSON fields | camelCase | `subscriptionStatus`, `isSuperLike` |
| Database columns | snake_case | `subscription_status`, `is_super_like` |
| Enum values | snake_case, same string everywhere | `premium_plus`, `non_binary` |
| TypeScript files | kebab-case | `college-domain.ts` |
| Kotlin files | PascalCase, matching the type | `DiscoveryScreen.kt` |

The camelCase/snake_case split stops at the database: Drizzle maps
`subscriptionStatus` to `subscription_status`, and the mapping is written out
explicitly in `schema.ts` rather than inferred.

Ids are always `<entity>Id` - `userId`, `matchId`, `photoId` - except the primary key
of the resource itself, which is `id`. All ids are uuids. Never call anything just
`user` when it is an id.

Timestamps are `created_at` in the database and `createdAt` in JSON, always UTC, always
ISO 8601 with an offset. `timestamptz` in Postgres, never a bare `timestamp`.

Booleans read as assertions: `isRead`, `isSuperLike`. Not `read`, not `superLike`.

## Headers

| Header | Direction | Meaning |
| --- | --- | --- |
| `Authorization: Bearer <jwt>` | in | The caller's access token |
| `x-request-id` | in and out | Correlation id. Echoed back; generated if absent |
| `x-user-id` | internal only | Resolved user id. Scaffolding, see below |
| `x-client-version` | in | Android build, for debugging |

`x-user-id` exists because token verification is not written yet: `requireAuth`
currently trusts it, which is why nothing behind it is protected. When JWT
verification lands, the subject claim replaces it and the header must be stripped at
the edge.

Names are in `HEADERS` in `packages/shared/src/http.ts`; read them from there rather
than typing the string.

## Versioning

One prefix, `/v1`, mounted in `apps/api/src/routes/index.ts`. Additive changes - a new
field, a new endpoint - do not bump it. A breaking change means `/v2` alongside `/v1`,
not a silent edit, because an installed Android build cannot be updated on demand.
