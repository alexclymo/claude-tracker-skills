# Worked example — the tracker system on a fake project

A self-contained, **non-working** illustration of the `tracker/` task system, applied
to a fictional empirical-economics paper. Nothing here runs: `code/main.py` raises
`NotImplementedError` and `tex/main.tex` is a skeleton that isn't meant to compile into a real
document. The point of the folder is the `tracker/` directory and the `AGENTS.md` standing-rules
block beside it.

## What the fake project is

*Commuting Time and Job Satisfaction* — a panel study asking whether longer commutes predict lower
job satisfaction, using the invented National Household Panel Survey (NHPS). It is deliberately
caught mid-stream: the data pipeline is nearly finished, estimation hasn't started, and the paper is
still a skeleton. That's what makes the tracker interesting to look at.

## How to read it

Read in the same order a real session would (`AGENTS.md` spells this out):

1. `tracker/INDEX.md` — the map: two live phases plus one archived, every task and its status.
2. `tracker/PRIORITIES.md` — what the next session would pick up, and why.
3. A task's detail file (`tracker/detail/T###_*.md`) — the full history behind whatever's in
   progress, including any ruling folded into its Notes.

Three things are worth noticing, because they are the format's whole reason to exist:

- **The two old rulings now live in task Notes.** The imputation rule is folded into `T101`'s
  Notes, and the ≥3-wave sample restriction into `T103`'s Notes — each states the current ruling
  and points to `ARCHIVE.md`, where the pre-migration text is preserved verbatim.
- **`T103`'s note carries an inline scope tag, `[spec: fixed-effects]`.** It binds only the
  fixed-effects robustness specification, not the pooled baseline. A fact that isn't universal is
  tagged so nobody over-applies it.
- **`T103` carries filled stopping criteria** because it's the in-progress task someone might work
  on unsupervised; the not-yet-started tasks leave that section empty, as the format intends.

## Layout

```
example/
  README.md          this file
  AGENTS.md          standing-rules block + this project's settings (loaded every session)
  CLAUDE.md          one line, `@AGENTS.md`, so Claude Code loads the same rules
  tex/main.tex       skeleton paper — placeholder, does not compile to real results
  code/main.py       skeleton pipeline — placeholder, raises NotImplementedError
  tracker/
    INDEX.md         the map (status of everything)
    PRIORITIES.md    what to do next
    JOURNAL.md       rolled-off session history
    ARCHIVE.md       closed-phase tables
    detail/          one file per task (T###)
```

Everything here is fictional and safe to read, copy, or adapt.
