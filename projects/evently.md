# Evently — QR + selfie photo finder for events

Live at evently-abdu1wahid.vercel.app (note: the bare `evently.vercel.app`
belongs to someone else — never use it). Built 6 Dec 2026; demo complete and
live the same day, 13/13 test steps passing.

## What it does
Guests scan a QR, take a selfie, and see only their own photos from the event.
The selfie is never stored. Photographer branding, retention controls and a
printable standee are part of the product. Bulk upload resizes in the browser
(≤2048px) before anything is sent.

## Decisions and lessons
- Renamed ShaadiSnap → Evently on day one: it serves all event types, not
  only weddings. Theme "Celebration" (ivory/burgundy/gold tokens).
- **Standing rule born here: a smoothness standard carries between projects,
  scenes never copy.** The first 3D landing was rejected for copying Apna
  Kiryana's journey; the replacement ("The Photo Drift") is its own scene.
- Indexing worker runs tfjs-WASM because tfjs-node bus-errors in that
  environment — test the runtime you will actually ship on.
- Storage economics: private bucket, 5-minute signed URLs; free 1 GB ≈ 2,000
  resized photos. Purge cron + rate limit (10/IP/10min) from day one.
- Access rule: one account-level token per platform, never per-project tokens.

## Open
Matching-threshold tuning (0.6 starting value), matching unit tests, worker
hosting (runs on demand for now).

## Update — 20–21 Dec 2026: keep-alive proven, with a warning
- **20 Dec:** Supabase warned the project was scheduled to pause for inactivity. A morning check showed all projects ACTIVE_HEALTHY — yet a sibling project paused the same evening. **A healthy snapshot in the morning is not a guarantee for the evening.**
- Keep-alive upgraded from a bare ping to a **read-only DB query + auth ping every 48h**; first live run 21 Dec: Evently ACTIVE_HEALTHY (ping 200, db_query=ok) — the mechanism is proven for healthy projects. Lesson: ping the database itself, not just the auth endpoint, and verify the automation's first live run before claiming a project is safe.
