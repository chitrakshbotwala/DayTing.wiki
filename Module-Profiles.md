# profiles

`apps/api/src/routes/profiles` · prefix `/v1/profiles`

What other people see: photos, the editable parts of a profile, and verification
state. Also the module that owns the media pipeline, which chat reuses.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/:userId` | Profile as a viewer sees it |
| PATCH | `/:userId` | Edit the profile |
| POST | `/:userId/photos/upload-url` | Signed URL for a direct upload |
| POST | `/:userId/photos` | Confirm an upload, record the key |
| DELETE | `/:userId/photos/:photoId` | Remove a photo |
| PATCH | `/:userId/photos/order` | Reorder photos |
| POST | `/:userId/verification` | Request selfie verification |
| GET | `/:userId/verification` | Verification state |

## Owns

Photos and verification state. Neither is modelled - no `photos` table yet, because it
needs a storage key, an ordering column and a moderation state, and the moderation
state depends on a classifier nobody has picked.

## Depends on

- `users` (read) for the non-photo half of a profile.
- Cloudflare R2, or Supabase Storage on the 1GB tier while the R2 account is being set
  up. Both sit behind the `MediaStore` interface in `routes/profiles/storage.ts`.
- moderation, for scanning a photo before it goes live.

## Upload flow

Three steps, on purpose: ask for a signed URL, PUT the bytes straight to object
storage, then confirm. A 10MB body never enters the Node process, the API's rate
limiter is not sized around uploads, and the same flow serves chat media.

Compression happens on the client before upload. Server-side derivative generation
(thumbnails) is not designed yet.

## Not implemented

All handlers, and both storage adapters - `r2Store` and `supabaseStore` throw
`NOT_IMPLEMENTED` from every method. `mediaStore()` already picks between them from
`MEDIA_PROVIDER`, so implementing one does not touch the callers.
