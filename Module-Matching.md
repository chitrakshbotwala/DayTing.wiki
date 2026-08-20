# matching

`apps/api/src/routes/matching` · prefix `/v1/matching`

Likes, the match that comes out of a reciprocal pair, and the deck of candidates.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/likes` | Like someone |
| POST | `/super-likes` | Like with `is_super_like` |
| POST | `/dislikes` | Blocked: nowhere to store it |
| GET | `/likes/received` | Who liked me (premium surface) |
| GET | `/matches` | My matches |
| GET | `/matches/:matchId` | One match |
| POST | `/matches/:matchId/unmatch` | Set status `unmatched` |
| POST | `/matches/:matchId/block` | Set status `blocked` |
| GET | `/recommendations` | Candidate deck |

## Owns

`likes` and `matches`, both fully modelled. The constraints do real work here:

- `likes_pair_unique` - a repeat like is a `409`, not a second row.
- `matches_ordered_pair` + `matches_pair_unique` - one row per pair whoever liked
  first, so two simultaneous likes cannot create two matches. Insert through
  `canonicalPair()` from `dayting-db`.

## Depends on

- `users` and `preferences` (read) for filtering the deck.
- notifications, for `new_match` and `new_like`.

## Not implemented

All handlers, and no ranking exists. The inputs for the deck are settled - the caller's
preferences row (gender preference, age band, distance, interests) minus people they
have already liked - but the ordering is not designed. Distance filtering also needs a
decision: `users.location` is free text today, so `distance_range_km` cannot be applied
without either geocoding or a coordinates column.

Dislikes stay 501 until there is somewhere to put them; the choice is a `swipes` table
or a `direction` column on `likes`. Until then the API cannot avoid re-showing someone
you passed on, which is the most visible consequence of the gap.

Per-tier like allowances are a product decision and not in the repo.
