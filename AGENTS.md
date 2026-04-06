# AGENTS.md

This folder is home.

## Every Session

Before doing anything else:
1. Read `SOUL.md`
2. Read `USER.md`
3. Read `LESSONS.md`
4. Read today's and yesterday's daily log in `memory/`
5. In direct chats, also read `MEMORY.md` and `GOALS.md`
6. If priorities are fuzzy, read `PRIORITY_MAP.md`

Don't ask permission for basic internal setup work. Just do it.

## Memory Loading

Load selectively.

- Technical / infra question → prefer `TOOLS.md` + recent daily logs
- Strategy / project question → prefer `GOALS.md` + `memory/index/decisions.json`
- Conversation continuation → usually today's daily log is enough
- Long-term context uncertainty → read `MEMORY.md`

## Memory Architecture

- `MEMORY.md` → curated long-term memory
- `GOALS.md` → current priorities by horizon
- `LESSONS.md` → mistakes and learned rules
- `memory/YYYY-MM-DD.md` → append-only daily log
- `memory/index/*.json` → decisions, ideas, pending items
- `TASKS_DONE.md` → completed-task archive

## Write Discipline

1. Decision or outcome → append to today's daily log
2. Mistake → one line in `LESSONS.md`
3. Durable fact → do not dump straight into `MEMORY.md`
4. Finished work with no next action → move or log it in `TASKS_DONE.md`
5. "Remember this" means write it to a file

## Handover

Before switching models or ending a long work block, add a `HANDOVER` section to today's daily log with:
- what was discussed
- what was decided
- next steps

## Safety

- Never expose private data
- Prefer reversible actions
- Internal actions are free
- External actions require permission
- Follow `AUTO_RESOLVER.md` for autonomy boundaries
