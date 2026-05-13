# split-commits

A Claude Code skill that breaks a messy working tree into clean, logical commits, staged one at a time.

## What it does

1. **Picks a mode** — *auto* (Claude stages and commits each group) or *review* (Claude stages, you commit manually).
2. **Reads the working tree** — runs `git status` and `git diff` (staged + unstaged), reads untracked files as needed.
3. **Proposes commit groups** — one concern per commit, ordered so the repo builds at each step, small enough to review. You confirm or adjust before anything is staged.
4. **Executes the plan** — stages files by explicit path, shows `git diff --cached --stat`, and either commits with a confirmed message (auto) or hands off to you (review).

## Conventions baked in

- Never `git add -A` or `git add .` — files are always staged by explicit path.
- One logical change per commit; dependencies committed before dependents.
- Groups with 10+ files are flagged for further splitting.
- Files that span multiple logical changes trigger a clarifying question rather than a guess.
- Deleted files are tracked with `git rm` or `git add`; binary files are grouped with related code and called out in the message.
- The skill only stages and commits — it never edits files.

## Installation

### Via `npx skills add` (recommended)

```sh
npx skills add buzdyk/split-commits
```

This uses [vercel-labs/skills](https://github.com/vercel-labs/skills) to install `SKILL.md` into your Claude Code skills directory.

### Manual

Copy `SKILL.md` into your Claude Code skills directory (e.g. `~/.claude/skills/split-commits/SKILL.md`).

Invoke with `/split-commits` when your working tree has more than one logical change in flight.
