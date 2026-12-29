# Setting up your agent

**If you are a person: never install this yourself. Ask your agent to do it.** The same goes for
upgrading, for setting up the tracker in a project, and for every change described below. These are the
things to say:

- *Install:* "Install the tracker skills from https://github.com/alexclymo/claude-tracker-skills for
  me. Follow `AGENT-SETUP.md` in that repo. Ask me first whether I use Claude Code, Codex, or both."
- *Set up a project,* in a new session at its root: "Set up a tracker for this project."
- *Upgrade:* "Upgrade my tracker skills from https://github.com/alexclymo/claude-tracker-skills,
  following `AGENT-SETUP.md` in that repo."

The rest of this page is for the agent doing the work, and for anyone curious about how it fits
together.

The tracker works with Claude Code, with Codex, or with both on the same projects, and none of them
is the default. The skills are plain Markdown instructions, and the tracker they build is plain
Markdown under git, so any agent that can read a skill and edit files should be able to run them.

Two things have to be true for any agent:

1. **It can find the skills.** They are installed once per computer, in the folder that agent reads.
2. **It loads the tracker's rules.** `tracker-setup` writes a short block of standing rules into the
   project's rules file, `AGENTS.md` or `CLAUDE.md`. The agent must load that file at the start of
   every session, without being asked. If it doesn't, the tracker just sits on disk unread.

| The user has | Install the skills in | Rules file |
|---|---|---|
| Claude Code | `~/.claude/skills/` | either |
| Codex | `~/.agents/skills/` | `AGENTS.md` |
| Both | `~/.claude/skills/`, linked from `~/.agents/skills/` | `AGENTS.md`, imported by `CLAUDE.md` |
| Another agent | wherever it looks for skills | the file it loads, usually `AGENTS.md` |

`tracker-setup` takes care of the rules file. A new project gets the rules in `AGENTS.md` and a
one-line `CLAUDE.md` that imports it, which works for every row above.

## For the agent: installing and upgrading

Do this for the user; don't hand them commands to run. If they haven't said which agents they use,
ask. Then:

1. Clone `https://github.com/alexclymo/claude-tracker-skills` to a temporary folder, or pull it if
   they already have a clone.
2. Look for existing `tracker-setup`, `tracker-close`, `tracker-audit` and `tracker-lookup` folders
   (or links) in the skills folders below. If there are any, this is an upgrade: delete the old copies
   of those four, and nothing else, so files a newer version dropped go with them.
3. Copy all four folders, never one alone: `tracker-close` and `tracker-audit` read files from
   `tracker-setup`. Change nothing in them.

   ```bash
   # Claude Code, or both
   mkdir -p ~/.claude/skills && cp -R <clone>/skills/* ~/.claude/skills/
   # Codex only
   mkdir -p ~/.agents/skills && cp -R <clone>/skills/* ~/.agents/skills/
   ```

4. For both, link the same copies for Codex. If real copies of the four are there from a Codex-only
   install, delete them first. Links that already exist survive an upgrade, so skip those, but a
   release that adds a skill needs a new one.

   ```bash
   mkdir -p ~/.agents/skills && ln -s ~/.claude/skills/tracker-* ~/.agents/skills/
   ```

5. Check that each folder has a readable `SKILL.md` everywhere it should, then tell the user what you
   installed and where, which version (`tracker-format` in
   `tracker-setup/references/agents_md_block.md`), and to start a new session and say "set up a tracker
   for this project" at a project's root.

For another agent, use the folder it reads for skills. If a skill mentions a tool you don't have,
use your nearest equivalent or ask in chat. To keep the skills inside one project, use that
project's `.claude/skills/` or `.agents/skills/` instead. On a second computer, do all of this again
there: these folders don't sync. A fork's `tracker-audit` checks this repo for new releases, unless
its address there is changed.

## The rules file

**Rules in `AGENTS.md`** suit every agent. Claude Code reads `CLAUDE.md`, so that file holds one line,
which Claude Code replaces with the contents of `AGENTS.md`:

```
@AGENTS.md
```

Rules meant only for Claude Code can go below that line. Keep the line even though recent versions of
Claude Code can read `AGENTS.md` by themselves: older ones don't, and by default a `CLAUDE.md` in the
project folder or any folder above it makes Claude Code skip `AGENTS.md`.

**Rules in `CLAUDE.md`** are fine too, if that is what a project already has: the skills leave them
there. Agents other than Claude Code then need a one-line `AGENTS.md` beside it:

```
Read CLAUDE.md in this folder: it holds this project's rules.
```

`tracker-setup` adds that line when an agent other than Claude Code runs it. If the project was set
up in Claude Code and the user starts using Codex later, add it then, or move the rules as below.
Point one way only: never have the two files refer to each other.

**To move a project from `CLAUDE.md` to `AGENTS.md`,** rename the file and create the one-line
`CLAUDE.md`. First make sure release 3.9 or later is installed on every computer that opens the
project.

## Differences between agents

- **Commits and pushes.** Codex's sandbox blocks writes to the git database, and internet access, by
  default. Expect it to ask before a skill commits or pushes; audit's check for a newer release is
  skipped, with a note, if it can't get online. To allow commits for one project, list that
  project's exact git directory under `writable_roots` in the `sandbox_workspace_write` section of
  `~/.codex/config.toml`.
- **Size limit.** Codex stops adding instruction files once they reach 32 KiB in total by default, so
  a very long rules file may not load in full. The tracker block itself is small.
- **Subagents and question boxes.** `tracker-lookup`, and `tracker-audit` on a big tracker, hand
  reading to subagents, and audit asks its questions in a question box. An agent with neither does the
  same work inline and asks in chat.
- **Hooks, memory and permission rules** belong to each agent and do not carry over to another.

## What has been tested

- **Claude Code:** daily use on real projects since the system began.
- **Codex** (December 2026): all four skills ran end to end on small throwaway projects, a few runs in
  all, with the rules in `AGENTS.md` and, for setup, in `CLAUDE.md` too. It has also read a real
  project's tracker correctly through linked skills.
- **Not yet tested:** running the skills on real projects under Codex; the audit's walkthrough
  outside Claude Code; installing for an agent other than these two.

Paths and settings change quickly, so check them against your agent's own docs. A local model run
*through* Claude Code (for example via Ollama) counts as Claude Code here, though smaller models
follow long skills less reliably.
