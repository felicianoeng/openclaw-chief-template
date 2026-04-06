# OpenClaw Chief Template

Turn your OpenClaw workspace into a practical chief-of-staff / operator system.

This is a **sanitized starter kit** inspired by a real production setup, but stripped of:
- secrets
- personal memory
- private projects
- tokens, account IDs, internal URLs

## What you get

- `AGENTS.md` with startup and memory rules
- `SOUL.md` for tone and operating style
- `USER.md.example` to define who the assistant is helping
- `GOALS.md.example` to define strategic direction
- `PRIORITY_MAP.md` for weekly focus
- `AUTO_RESOLVER.md` for autonomy boundaries
- `HEARTBEAT.md` for recurring operational checks
- `TASKS_DONE.md` for completed-task archive
- `memory/` scaffold with indexes
- `docs/` with setup notes

## Philosophy

This repo is not trying to be generic enterprise sludge.
It is meant to be:
- opinionated
- lightweight
- file-based
- easy to adapt
- useful on day 1

The core idea is simple:

**cash-flow priorities, memory discipline, and recurring operational loops beat fancy agent theater.**

## Install

1. Clone this repo somewhere local.
2. Copy the template files into your OpenClaw workspace.
3. Replace placeholders in:
   - `USER.md.example`
   - `GOALS.md.example`
   - `TOOLS.md.example`
   - `HEARTBEAT.md`
4. Rename the `.example` files you want to activate.
5. Review `AUTO_RESOLVER.md` before letting the assistant act freely.

## Recommended workspace files

- `SOUL.md`
- `USER.md`
- `AGENTS.md`
- `GOALS.md`
- `MEMORY.md`
- `LESSONS.md`
- `PRIORITY_MAP.md`
- `AUTO_RESOLVER.md`
- `HEARTBEAT.md`
- `TASKS_DONE.md`
- `memory/YYYY-MM-DD.md`
- `memory/index/*.json`

## What NOT to commit from your real workspace

- `.env`
- `openclaw.json`
- raw `memory/` logs from real usage
- client names and account IDs
- private calendars, inbox exports, notes
- project folders with proprietary work

## Suggested use cases

- founder chief of staff
- operator workspace
- agency command center
- personal execution system
- OpenClaw course/demo starter

## License

MIT
