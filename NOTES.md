# Note on changes to `app.py`

All fixes are in `Stantech_Backend_Task_v3/stage2_starter/app.py`, each marked with a `FIX` comment explaining why. I checked each against a throwaway copy of the database, including concurrent requests for the race conditions. There is no committed test suite.

## Part 1: tickets

- **#4127, wrong follow-up time:** the local time was stored as if it were UTC, so every follow-up was off by the tenant's offset (+5:30). A naive `due_local` is now read in the tenant's timezone and converted to UTC. An input that carries its own offset (`+05:30`, `Z`) is respected rather than discarded.
- **#4131, apostrophe crash:** the search SQL was built by string interpolation. It now uses bound parameters through the ORM, which also closes a SQL injection hole. `%`, `_` and `\` in the search term are escaped so they match literally.
- **#4140, repeated record:** `.limit(page_size + 1)` returned an extra row per page. It is now `.limit(page_size)`.

## Part 2: what else I found and changed

- **Duplicate WhatsApp message:** `Idempotency-Key` was stored but never checked, so the agent's retries queued a second message. Retries with a known key now return the original message. A unique `(tenant_id, idempotency_key)` constraint covers two retries arriving at once. Reusing a key with a different payload returns 409.
- **Two reps on the same lead:** `claim_lead` read the owner, checked it, then wrote it, so parallel claims could all succeed. It is now one atomic conditional `UPDATE`, and only one caller wins. A retry by the winner returns 200.
- **Cross-tenant data leak (most serious):** `GET /leads/{id}/notes` ignored the tenant, so any tenant could read another's notes, including Zenith's confidential note on lead 50. The lead must now belong to the caller's tenant, otherwise 404.
- **Follow-ups never marked done:** nothing set `done`, so the agent's every-minute poll kept receiving the same follow-up and could re-act on it. I added `POST /followups/{id}/done` (tenant-scoped, idempotent) and bounded `within_minutes` to 0-1440.
- **Unknown tenants accepted:** an `X-Tenant-Id` for a tenant that doesn't exist is now rejected with 401.
- **SQLite under parallel workers:** WAL mode and a 30-second busy timeout, to avoid "database is locked" 500s.
- **N+1 queries:** the lead list loads owners in the same query (2 queries for 42 leads instead of about 43).

## Deliberately left alone, or not covered

- **Existing follow-up rows:** rows saved before the fix are still 5½ hours late. A blind shift could corrupt correct rows, so repairing them is a decision for whoever owns the production data.
- **Schema change needs a migration:** the new unique constraint is created by `seed()`, which recreates the tables. A live database needs a migration and a cleanup of any existing duplicate keys.
- **Two workers can still pick up the same follow-up:** both can see it before either marks it done. Preventing that needs a claim-style endpoint.
- **No authentication:** `X-Tenant-Id` and `X-User-Id` are trusted as sent, and the server listens on `0.0.0.0`. Real auth is a design change beyond this review.
- **Messages stay `queued`:** nothing delivers them.
- **`channel` and `stage` accept any string**, and `send_message` has no ownership check. The brief states no rules, so I didn't invent any.
- **Note-writing rule** (only the owner or the agent can add notes to an owned lead): kept as intended.
