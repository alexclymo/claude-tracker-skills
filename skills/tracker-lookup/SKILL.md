---
name: tracker-lookup
description: Use when the user asks to check past work — "check what we've done", "have we tried this before", "look back at our earlier work", "what did we decide about X" — or when the agent is stuck, about to design or replace something the project may have built before, or suspects the project's task docs, code, or history hold the answer. Searches the project's tracker/, code, and git through a coordinator subagent and leaves a dated report. Manages project task *documents* on disk, not the agent's own in-session task tools, which never persist.
---

# tracker-lookup

Finds what this project already learned before you decide. One coordinator subagent does the
search, so your context gets ten lines, not the search. Default afterwards: **port and adapt**
what the project already does; departing from it needs a stated reason.

## 1. Frame (you, the main session)

Write the brief. Search finds only what it is pointed at, so name the mechanism every way:

- **Decision:** what is being chosen, in one sentence; the task ID if one fits.
- **Names:** the mechanism's other names — function and setting names, old task titles, the
  term another part of the project would use for the same thing.
- **Prior instances:** where else this project did *the same mechanism* — sibling applications or
  models `AGENTS.md` or `CLAUDE.md` lists (newest production tree, not lineages it marks retired).
  The closest one, not the nearest code, is where the lessons are.

## 2. Coordinator

Start one subagent on a capable model with the brief plus sections 3 and 4 of this file verbatim.
This project only, unless the user named another. Without subagents, do 3 and 4 yourself.

## 3. Search (coordinator)

**Tracker first; it holds the why and the failures.** Grep `tracker/` (INDEX, `detail/`,
`ARCHIVE.md`, `JOURNAL.md`), `AGENTS.md` and `CLAUDE.md` for the names, skipping the tracker block.
Open only hits. For each:

- Read to the final decision or the end of the Progress log; a log entry records a belief at
  the time, which a later entry may overturn.
- Note `★ SUPERSEDED`, `abandoned`, and scope tags like `[model-B]`: a rule for one model is
  evidence for another, not a rule for it.
- Once you find the production rule, grep each of its function and setting names across
  `tracker/` and open every file that hits: why a setting has its value, and what the next value
  broke, sits under that name — often deep in a long log, not in the task's own words.
- An earlier report in `tracker/lookups/` is a lead, not evidence: check it against its sources.

**Then the code, aimed by what the tracker named, or by the brief's names if it named nothing.**
Send one or two searchers (a mid-tier model is enough; give each the exact files, names and
question) at the closest prior instance's newest production code — the function that does the
work *and* the driver or entry point that calls it, where its settings, bounds, starting values,
schedules and convergence gates live — and at git: `git log -S<name>` / `-G<regex>` for when it
changed, commit messages, comments naming an incident. Search inline if you cannot start
subagents or the whole project is a handful of files; report the same way.

Stop at the final decision. If both passes find nothing, say so; do not widen the search.

## 4. Report (coordinator)

Before writing, open the one or two sources the decision rests on yourself.

If `tracker/` exists, write `tracker/lookups/YYYY-MM-DD_<topic>.md`:

```markdown
# Lookup — <topic>

*File type: **snapshot** — written once on YYYY-MM-DD, never edited; later work may supersede it.*
Question: <the decision>

## What we do now
<the production rule; its settings, bounds, start and stop rules; scope tag; where it lives>
## Tried and rejected
<each approach, why it failed, status (still rejected / superseded by X / abandoned), source>
## Reuse vs change
<what to port as-is; what must be adapted for this case, and why>
## Sources
<task IDs, rulings, files, commits>
## Looked, found nothing
<places searched that held nothing relevant>
```

Return at most ten lines: the production rule, the rejected approaches in a phrase each, and
the report's path. No `tracker/`: write no file; return the whole report instead.

## 5. After (you)

Read the summary. If a task fits, add to its detail file's `## Notes`:

`- **Lookup YYYY-MM-DD — <topic>.** <main findings, ≤3 lines>. Report: tracker/lookups/<file>.`

If that makes its `## Current state` untrue, rewrite the head in the same edit, with
`*Refreshed: <today>*`. No task fits: skip this and tell the user where the report is. No
`tracker/`: give the user the report in chat. Edit no other tracker file, and never commit:
`tracker-close` commits `tracker/` with the rest of the session.
