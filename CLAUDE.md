# Project Instructions for AI Agents

This file provides instructions and context for AI coding agents working on this project.

<!-- BEGIN BEADS INTEGRATION v:1 profile:minimal hash:6cd5cc61 -->
## Beads Issue Tracker

This project uses **bd (beads)** for issue tracking. Run `bd prime` to see full workflow context and commands.

### Quick Reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
```

### Rules

- Use `bd` for all DURABLE task tracking: file the issue before writing the code. TodoWrite is a different layer and is NOT banned here; see "Task tracking vs. execution structure" below.
- Run `bd prime` for detailed command reference and session close protocol
- Use `bd` for WORK STATE only. Memory is files, not `bd remember`; see "Task tracking vs. execution structure" below.

**Architecture in one line:** issues live in a local Dolt DB; sync uses `refs/dolt/data` on your git remote; `.beads/issues.jsonl` is a passive export. See https://github.com/gastownhall/beads/blob/main/docs/SYNC_CONCEPTS.md for details and anti-patterns.

## Agent Context Profiles

The managed Beads block is task-tracking guidance, not permission to override repository, user, or orchestrator instructions.

- **Conservative (default)**: Use `bd` for task tracking. Do not run git commits, git pushes, or Dolt remote sync unless explicitly asked. At handoff, report changed files, validation, and suggested next commands.
- **Minimal**: Keep tool instruction files as pointers to `bd prime`; use the same conservative git policy unless active instructions say otherwise.
- **Team-maintainer**: Only when the repository explicitly opts in, agents may close beads, run quality gates, commit, and push as part of session close. A current "do not commit" or "do not push" instruction still wins.

## Session Completion

This protocol applies when ending a Beads implementation workflow. It is subordinate to explicit user, repository, and orchestrator instructions.

1. **File issues for remaining work** - Create beads for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **Handle git/sync by active profile**:
   ```bash
   # Conservative/minimal/default: report status and proposed commands; wait for approval.
   git status

   # Team-maintainer opt-in only, unless current instructions forbid it:
   git pull --rebase
   git push
   git status
   ```
5. **Hand off** - Summarize changes, validation, issue status, and any blocked sync/commit/push step

**Critical rules:**
- Explicit user or orchestrator instructions override this Beads block.
- Do not commit or push without clear authority from the active profile or the current user request.
- If a required sync or push is blocked, stop and report the exact command and error.
<!-- END BEADS INTEGRATION -->


## Build & Test

Backend, from the repo root:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test --workspace
```

Frontend, from `frontend/`:

```bash
npm test
npm run build      # vue-tsc gate: green vitest does not mean a green build
npm run e2e        # Playwright; builds the SPA and starts the backend itself
```

## Architecture Overview

Rust (Actix-web, actix-ws) backend and Vue 3 + Vite + TypeScript SPA, served by one binary.

- `src/domain`: pure turn engine. `src/ws`: connections and dispatch. `src/persist`: JSON snapshots.
- `frontend/src/stores`: the Pinia `room` store is the client's single source of truth.
- Runs on Fly.io as exactly ONE Machine (`fly.toml`); a push to `main` deploys, except docs-only pushes.
- Decision record: `docs/superpowers/specs` (plans in `docs/superpowers/plans`).

## Conventions & Patterns

- Read `.claude/memory/turn-tracker-turn-engine-invariants.md` before changing `src/domain/room.rs`,
  and `.claude/memory/turn-tracker-ws-connection-invariants.md` before changing `src/ws/connection.rs`.
- All user-visible frontend text goes through vue-i18n.

## Task tracking vs. execution structure

<!-- This section sits deliberately OUTSIDE the managed Beads block: `bd setup claude`
     rewrites the lines between the BEGIN/END markers wholesale. -->

The generated Beads block bans `TodoWrite`. **That ban is overridden here**, which the block
itself sanctions: *"Explicit user or orchestrator instructions override this Beads block."*

| | Owns | Lifetime |
|---|---|---|
| **bd** | what work exists, dependencies, what is ready next | across sessions |
| **TodoWrite / TaskCreate** | how a procedure gets followed — the checklist a skill hands you | within the turn |

Banning `TodoWrite` does not move that state into bd; it deletes it, and with it the
enforcement mechanism of every skill that hands you a checklist (systematic debugging,
test-driven development, verification before completion). **File the issue before writing
the code**, then use `TodoWrite` for the procedure.

**bd owns work state only; memory stays in files**, never `bd remember`.

### After any `bd setup claude` or beads upgrade

The managed block is regenerated and the ban comes back. Check it:

```sh
sh .beads/check-block.sh     # 0 = ok, 1 = the override was clobbered, 2 = UNKNOWN
```

It is a script rather than a grep line in this file on purpose: a probe written inside the
file it probes matches its own documentation (see the script's header).

## Working rules

- **Parking lot.** An idea that is out of scope for the current work goes to
  `docs/parking-lot.md` (dated, with where it came from); that includes anything a spec or plan
  would call "deferred" or "later" — the spec or plan may point at the entry but must not be the
  only place it lives. Read `docs/parking-lot.md` when scoping or brainstorming the next piece of
  work, not at session start. Notes about ANOTHER project don't go here: use
  `sb add --project <x> "…"` once the `sb` CLI provides it; until then put them in that project's
  parking lot if reachable, else tell the user.

## Session routine

- **Handoff.** This repo follows the `handoff` skill (`NEXT.md` plus `handoff:` commits); read it for the rules.
- Session start: ask the `.claude/handoff.json` question (default: "How did the last change go?") and log the dated answer in `NEXT.md`'s feedback log.
- Then show what changed since the newest commit whose subject starts `handoff:`.
- Session end: update `NEXT.md` and commit it on its own, with a subject starting `handoff:`.
- A squash merge to the default branch also gets a subject starting `handoff:`.
