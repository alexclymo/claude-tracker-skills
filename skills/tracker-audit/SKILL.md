---
name: tracker-audit
description: Use when the user asks to audit the task tracker, clean up the task docs, or says the docs feel stale, out of date, or contradictory — triggers like "audit the task tracker", "clean up the task docs", "the docs feel stale", "reconcile the tracker", "health check the tracker". Human-run only, never started unasked. Reads the files agents actually load — INDEX, PRIORITIES, the tracker block, open tasks' detail files — for claims that are no longer true, reports at most ten findings ranked by what an agent would get wrong, offers a walkthrough in blocks of five questions, and fixes only what the user approves. Also offers the tracker-format migration when a project's block is older than the skill. Manages project task *documents* on disk, not the agent's own in-session task tools, which never persist.
---

# tracker-audit

The human's periodic sweep of a `tracker/`, never run unasked. Report first: nothing is edited
until the human approves specific items. It never declares a retirement — "X is dead, Y is current"
is the human's call; the skill can only ask. Templates and checks are in
`../tracker-setup/references/`, relative to this skill's directory.

The **rules file** is whichever of `AGENTS.md` and `CLAUDE.md` holds the tracker block; look in
both. If both hold one, ask which to keep.

## 1. Scope

Stop if there is no `tracker/`. Default scope is what agents load: `INDEX.md`, `PRIORITIES.md`, the
tracker block, any doc the rules file says to read every session, and the `detail/T###_*.md` files
of tasks whose INDEX status is not `done` or `abandoned`. A **deep** run, only when asked, adds
closed tasks' files and code comments. State the scope first, in a paragraph.

## 2. Format

First the release, from the public repo:

```bash
curl -fsS --max-time 10 https://raw.githubusercontent.com/alexclymo/claude-tracker-skills/main/skills/tracker-setup/references/agents_md_block.md | grep -o 'tracker-format: [0-9.]*'
```

This skill's version is the stamp in `agents_md_block.md`; the project's is in the rules file
(`grep -o 'tracker-format: [0-9.]*'`). Compare major, then `N` in `3.N`, as integers; a bare `3` is
3.0. If the project is newer than this skill, stop before anything else: name both and offer to
upgrade the skills (the repo's `AGENT-SETUP.md`), then rerun. If only the release is newer, say so in one line —
upgrading is the user's choice — and go on. If the fetch fails, say so and go on.

No stamp in the project means format 1; no block in either file is too, and the migration's step 4
adds the block. Below 3: the migration (last section) is the first item of your report, and the rest
of the audit reads the files as they are. At 3: compare the headers of INDEX (everything above
`## The path forward`) and PRIORITIES (above `## Notes for next session`) and the tracker block
(from the line starting `<!-- BEGIN tracker` through `<!-- END tracker -->`, whole lines in both
files, never a first substring hit) against the templates and `agents_md_block.md`. JOURNAL and
ARCHIVE are append-only and never regenerated. If any differ, queue a regeneration for step 6 —
replace the region, keep PRIORITIES' `*Last updated:*` date, rename any `R:Claude` column in INDEX
to `R:Agent`, touch nothing else — and say so in one line, naming the version it brings the project to. It is not a finding.

## 3. Three looks

Read-only. Work inline; above roughly 30,000 in-scope words, split the reading across read-only
subagents.

- **State files against each other.** For every task PRIORITIES names, does its verb — "start",
  "pick up", "continue", "done" — match the INDEX status? Does each `## The path forward` bullet
  (≤10 of them) still describe what the tables show? Is any row `blocked` on a task that is `done`
  or `abandoned`? Is any `in-progress` task's detail-file `*Refreshed:*` date older than the
  third-newest entry in `Recent sessions`?
- **Heads against their own logs.** For each in-scope detail file, largest first: does
  `## Current state` agree with the last few Progress-log entries — status, approach, what is open,
  every file and symbol it names?
- **Docs against code.** Grep for each function, file, and symbol that an in-scope head, the
  tracker block, or an in-scope doc asserts is current — grep only, do not read the codebase; no
  hits is a finding with a clean "true", unless it may simply have been renamed, which makes it a
  question. Any `file:line` anchor. Any approach, model, or task the docs describe as live that the
  code, the git log, or a later log entry shows was retired.

Then the three numbers from `checks.md` — PRIORITIES words (cap 2,000), INDEX words (>10,000
suggests archiving closed phases), the largest open-task detail files (>15,000 words) — mentioned
only when over threshold. Closed tasks are never measured.

## 4. Report

Ten findings at most, ranked by one question: if an agent loaded this file tomorrow and believed
it, what would it get wrong, and how likely is that? Two headings:

- **Wrong** — the doc asserts something false. Each: where (file and section name, never a line
  number); what it says; what is true and how you know, from the most primary source you can reach
  — the code, the commit, the log entry — never another tracker file alone. If you cannot establish
  what is true, you have a question, not a finding.
- **Long** — a count, with at most three files named. Nothing here is false; it costs context.

Then **Questions**, at most five: what you could not establish, and each suspected retirement as a
yes/no naming both halves with the evidence for each. A suspected retirement is never a finding;
questions beyond five wait for the next audit.

```
## Wrong (4)
1. detail/T105_… › Current state — says the extractor is unbatched. True: batched since commit
   3f2a1 (extract.py, `batch_rows`).
…
## Long (2)
- detail/T110_… 16,400 words. INDEX 10,900 words — Phase 0 is all done; archive it?
## Questions
- Is the two-stage estimator retired in favour of the joint one? T201's head prescribes two-stage;
  the last four commits to estimate.py use joint. yes / no
Shall I walk you through these in blocks of five?
```

Then stop.

## 5. Walkthrough

On yes: take the findings and questions in ranked order, five at a time, with your
question tool if you have one (a block may take two calls), else in chat. Each question states the
item in a line and offers **fix as proposed**, **skip**, and a free answer — the human's own ruling, or
yes/no for a retirement. Apply the block's approved items (step 6) before offering the next five.
Stop when the human says so or the list is empty.

## 6. Apply

Approved items only, each at its source, in the file's declared write mode. Correct a head or a
bullet where it stands. Set a status to what is true; repoint or clear a `Depends` that can never
clear. A **Long** item has two sanctioned fixes: archive a closed phase — its whole table moves to
`ARCHIVE.md` under `### Phase N — <name> (closed YYYY-MM-DD)`, leaving a one-line pointer in INDEX —
or move PRIORITIES content into the relevant detail file. An over-long detail file is reported, not
restructured. Nothing is deleted.

A **yes** to a retirement question is the one case that sweeps: grep the retired name and its
aliases across `tracker/`, the rules file and, on a deep run, code comments; mark each head or
bullet that asserts it is current with `★ SUPERSEDED by <current thing> (YYYY-MM-DD)`, optionally
followed by `: <one line>`; set rows for tasks that *are* the retired thing to `abandoned`; repoint
or abandon anything `blocked` on them; leave Progress logs and `Recent sessions` alone — they are
history. Refresh every `Refreshed:` date you touch.

Regeneration queued in step 2 is its own yes/no question, asked once after the last block or when
the walkthrough is declined, stating what the replaced region drops; apply it only on yes. Copy
the rules file to scratch first, then diff against that copy: only the block may differ, else
restore.

Commit `tracker/` and the rules file together, code comments separately, following the project's `##
Project settings` exactly as `tracker-close` does: layout D, or a gitignored tracker, skips the
commit with one sentence; push only if `Repo visibility` is `private` — if missing, ask once and
record it.

## Migration to format 3

Offered whenever the stamp is below 3. Show this plan filled in for the project, then apply it only
on an explicit yes.

1. Copy the decisions record verbatim into `ARCHIVE.md` under
   `### Decisions (format v2, retired YYYY-MM-DD)`: the ledger table, then each `detail/D##_*.md`
   in full under `#### D## — <title>`, minus its own title line and with its headings demoted below
   the `####`. For a format-1 tracker (inline `### D##` entries, no D-files) copy `DECISIONS.md` in
   full. Then delete `DECISIONS.md` and `detail/D*.md`.
2. List every ruling that still appears to be in force and ask, per ruling: fold it into a task's
   `## Notes` as a dated note, put it in the rules file below the block as a project rule, or leave
   it archived.
3. Replace the INDEX and PRIORITIES headers by structure (step 2's regions; if the anchor heading is
   absent, the header is everything above the first `## ` heading) with the template headers, and
   delete the italic template note under `## The path forward` if one is there. Rewrite any INDEX or
   PRIORITIES bullet, and any section of an open task's file other than its Progress log, that cites
   a `D##` to point at the task or the archive instead, refreshing that head's date; repoint or drop
   any link to a file this migration deleted. Progress logs, `Recent sessions` and JOURNAL are
   history: leave their wording.
4. Replace the tracker block with `agents_md_block.md`'s as in step 6; if there is none, add it
   after the project's own text, in the file `tracker-setup` step 4 picks; `## Project settings` is
   untouched. Grep the rest of the rules file for `DECISIONS` and `D##`; report hits.
5. Commit `tracker/` and the rules file together, exactly as step 6 does — layout D, or a gitignored
   tracker, skips with one sentence.
