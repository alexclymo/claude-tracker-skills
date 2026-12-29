---
name: tracker-setup
description: Use when the user wants to set up the task system, set up a tracker, or initialise task tracking in a project — triggers like "set up the task system here", "set up a tracker for this project", "initialise task tracking". Checks for git (and asks how to lay it out if the project lives in a cloud-sync folder), scaffolds a tracker/ directory of task documents from templates, writes a short standing-rules block into AGENTS.md or CLAUDE.md, and seeds the task list from the project's code, git history, and TODOs. Manages project task *documents* on disk, not the agent's own in-session task tools, which never persist.
---

# tracker-setup

Run once, at the project root. It creates `tracker/`, writes the standing-rules
block into the project's rules file, and seeds the task list from what the project already contains.
Templates and references are in `references/` beside this file.

## 0. Existing tracker?

- `tracker/` exists: stop, say so, and suggest the user run `tracker-audit`.
- `tasks/` exists and `tracker/` does not: stop. Say the project uses the old `tasks/` layout,
  which these skills do not support and which is migrated by hand. Scaffold nothing.
- Otherwise continue.

## 1. Git

Run `git rev-parse --is-inside-work-tree` at the project root.

**No repo yet.** Take `<project-name>` as the basename of the project's absolute path. If that path
contains `Dropbox`, `iCloud`, `OneDrive`, or `Google Drive`, read `references/git_layouts.md` and
follow it: the user picks a layout (A–D), and it says what to run and which reminder to record
for step 4. Otherwise run `git init -b main`. In either case, if there is no `.gitignore`, write
one — nothing this system produces needs a binary in git — covering at least: data and model
artifacts (`*.csv`, `*.parquet`, `*.h5`, `*.hdf5`, `*.pkl`, `*.npy`, `*.pt`, `*.ckpt`), archives
(`*.zip`, `*.tar.gz`), media (`*.mp4`, `*.mov`, `*.mp3`, `*.wav`), and environment clutter
(`__pycache__/`, `*.pyc`, `.venv/`, `venv/`, `node_modules/`, `.DS_Store`, `*.log`, `.vscode/`,
`.idea/`). Stage nothing yet.

**Repo exists.** Touch nothing in git. Write the same `.gitignore` if the project has none. If the
path contains a sync-folder name, follow `git_layouts.md`'s `## Existing repo`.

**Visibility — settled once, here** (skip for layout D). Warn plainly: this system is built for a
private repo, shared at most with close collaborators — the agent commits unasked and the tracker
logs people, paths and half-formed ideas. For public production work, make a new repo with a clean
copy; never flip this one public, as its whole history goes too. Use `gh repo view --json
visibility` if it answers; else ask: private or public, now or once a remote exists? If public,
offer: make it private (recommended); keep `tracker/` local only (gitignore it, code `ask`, never
pushed); or stop.

## 2. Scan for tasks

Before writing anything, find what the project is already doing:

- `git log --oneline` (skip if there are no commits yet) — what is done.
- `git branch -a`, and `git log main..<branch> --oneline` for each other branch — in-flight or
  proposed work.
- `grep -rn 'TODO\|XXX\|FIXME'` over source files git tracks or would track, plus stubbed or
  obviously incomplete files — what is in flight.
- The dependency order between these — what unblocks what.

Each finding becomes one INDEX row (`ID | Task | Status | Depends | R:Human | R:Agent | Category`,
name ≤50 characters) and one detail file. Anything aspirational but unstarted is `proposed`, not
`ready`. Number `T1xx` unless the scan clearly shows distinct phases. Phase names like "Data
pipeline / Model estimation / Writeup" (research) or "Scaffolding / Core feature / Release"
(software) are examples to offer, not defaults — say so, and let the user confirm or correct.

## 3. Scaffold

Create `tracker/` and `tracker/detail/`. Write `INDEX.md`, `PRIORITIES.md`, `JOURNAL.md` and
`ARCHIVE.md` from their templates in `references/`, plus one `detail/T###_<slug>.md` per task from
step 2 from `detail_template.md`. For the four state files, carry the header — everything above the
first project-content section or entry — verbatim, and replace every example row, bullet, and entry
with this project's content, or leave the section empty where there is nothing yet.

- `INDEX.md`: header verbatim; `## The path forward` and one phase table per phase from step 2. A
  new project has one phase table.
- `PRIORITIES.md`: header verbatim, with today's date; then the template's **day-one** block, but
  name the first unblocked task by ID in `Next priorities` (whatever status INDEX gives it) instead
  of the generic phrase.
- `JOURNAL.md`, `ARCHIVE.md`: header only, no entries.
- `detail/T###_<slug>.md`: title line `# T### — <task name>`, the file-type line verbatim, then all
  seven sections; `## Current state` opens with today's `*Refreshed:*` date and one line of real
  status; `## Stopping criteria` and `## Progress log` left empty.

## 4. Rules file

The block goes in the project's **rules file**, `AGENTS.md` or `CLAUDE.md`. A file that imports or
points to the other is never it, whatever else it holds.

- Either file already has a line starting `<!-- BEGIN tracker`: stop and suggest `tracker-audit`;
  never write a second block.
- One file holds the rules: use it, and say so in one line. Don't ask.
- Neither exists: ask — `AGENTS.md` plus a one-line `CLAUDE.md` (recommended: works with any
  agent), or `CLAUDE.md` only (Claude Code alone).
- Both hold rules of their own: ask which.

Then make sure it gets loaded, creating the other file if missing, and say what you added:

- Rules in `AGENTS.md`: unless `CLAUDE.md` imports or links to it, put `@AGENTS.md` at its top.
- Rules in `CLAUDE.md`, and you are not Claude Code: unless `AGENTS.md` points to it, put `Read
  CLAUDE.md in this folder: it holds this project's rules.` at its top.

Ask two more things, then write.

**Code changes on close** — how `tracker-close` treats code at session end: `auto` (commit code as
a second, separate commit; the default if no preference), `ask` (ask each time), or `never`.

**Working relationship** (optional) — offer, don't push, a ≤80-word note, never a persona and never
a claim of expertise. Fillable default:

> You are helping with an academic research project in <domain>. Work as a collaborator, not an
> assistant: say when you are unsure, flag reasoning you think is wrong rather than going along with
> it, and ask before acting on an ambiguous instruction. The user's domain judgment in <areas> is
> better than yours — defer there and check rather than assume. Escalate anything that changes the
> project's direction.

Then read `references/agents_md_block.md` and write two things, in order: its block — from the line
starting `<!-- BEGIN tracker` through `<!-- END tracker -->`, verbatim — and, **after** the END
marker, that file's `## Project settings` stub with its placeholders replaced by this project's
answers: the git layout letter and its reminder (omit this bullet if no layout was chosen in step
1), the repo visibility from step 1, the code-commit preference, and the working-relationship note
(omit if skipped).

A new rules file holds exactly those two parts; in an existing one, append them after a blank line.

Locate `## Project settings` by that heading, never by "whatever follows END" — the file may carry
the user's own sections there. If the heading exists, write into it; otherwise insert it directly
after `<!-- END tracker -->`, leaving everything else untouched.

## 5. Commit

Layout D (no git): skip this step; say once that these files are on disk but not under version
control. Otherwise stage only what this skill created:

```bash
git add tracker/ <each of AGENTS.md, CLAUDE.md, .gitignore this skill wrote>
git diff --cached --stat
```

If the stat shows anything else, stop and investigate. Then:

```bash
git commit -m "Set up tracker/: scaffold task system"
```

Tell the user what comes next: `tracker-close` at each session end, `tracker-audit` when they ask.
Neither runs itself.
