# NEXT

## Where we are
Live at https://whosego.app on Fly.io. The last code changes were the turn clock, the host shuffle and
closing a room when its last player leaves (2026-09-17). On 2026-12-20 the project-start ritual ran:
Beads, a secret-scan commit hook, the parking lot and this file. Serena's files, your personal profile
and session ids were then taken out of the repo. No app code changed. All of it was pushed that day.

## How to run
- Tests: `cargo test --workspace`, then `npm test` and `npm run build` in `frontend/`.
- App: build the frontend, then `STATIC_DIR=frontend/dist BIND_ADDR=0.0.0.0:8080 cargo run --release`.

## How it behaves
One player creates a room, the others join by code or QR, and every phone shows whose turn it is and
how long the turn has lasted. Baseline on 2026-12-20: 158 Rust and 140 frontend tests, all passing.

## Try this
A live round on two phones, on mobile data with wifi off (issue `turntracker-5h6`):
- Watch the turn clock on both phones, then shuffle the order as host.
- Background one phone for 5 minutes, then come back to it.
- Put one phone in aeroplane mode for 30 seconds, then watch it for two more minutes.
- Remove or leave with every player and check that the room closes.

## Things you might notice
- Creating a room needs the beta token while `TT_CREATE_TOKEN` is set on Fly. Joining never does.
- The turn clock only counts up. There is no time limit, on purpose.

## Tell me if
- The two phones disagree about whose turn it is or how long it has lasted.
- A phone that comes back is skipped, stuck reconnecting, or shown as away.

## Housekeeping
- Any push to `main` that is not docs-only redeploys the live app.
- Rust is pinned to 1.100.1 in `rust-toolchain.toml`, `ci.yml` and the `Dockerfile`. Bump all three together.
- After the live round, decide whether to open room creation to everyone (`turntracker-dmt`).
- The repo is public but has no licence or README yet (`turntracker-0kr`).

## Known rough edges
- Undoing a turn does not restore a skip that the turn used up. Left as it is on purpose.

## Feedback log
_Your answers to the session-start question, dated, newest first._
