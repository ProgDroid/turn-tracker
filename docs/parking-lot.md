# Parking lot

Ideas that are out of scope for the current work. One bullet per idea: the idea, the date, where it
came from, and a pointer to a detail doc when there is one.

- **Background Web Push** (2026-12-20, from the MVP spec's deferred list): wake locked or pocketed
  phones. Needs a service worker, VAPID and stored subscriptions; iOS needs a PWA install. Worth it
  if players miss turns while away. Detail: `docs/superpowers/specs/2026-06-16-turn-tracker-design.md`.
- **Per-turn time limit** (2026-12-20, deferred when the turn clock shipped on 2026-09-17): wait until
  real games show what the right limit is. The server already stamps the start of each turn.
- **NFC "turn token"** (2026-12-20, from the MVP spec's deferred list): tap phones to pass the turn. A
  novelty, and iOS NFC is restrictive. Detail: `docs/superpowers/specs/2026-06-16-turn-tracker-design.md`.
- **Larger ideas** (2026-12-20, from the MVP spec's deferred list): Bluetooth seating order, score and
  round tracking, game templates, saved room configurations, long-distance async play. Detail:
  `docs/superpowers/specs/2026-06-16-turn-tracker-design.md`.
