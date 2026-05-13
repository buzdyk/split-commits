---
description: Break a large set of file changes into logical commits, staged one at a time
allowed-tools: Bash, Read, Glob, Grep, Edit, AskUserQuestion
---

# Split Commits

You are organizing a messy working tree into clean, logical commits. Follow these steps exactly.

## Step 1: Choose mode

Ask the user:

> **How do you want to commit?**
> 1. **Auto** — I stage and commit each group (you review after)
> 2. **Review** — I stage each group, you review and commit manually

Wait for their answer before proceeding.

## Step 2: Analyze changes

Run `git status` and `git diff` (staged + unstaged) to understand all changes. For untracked files, read enough of each to understand what they contain.

Build a mental model of what changed and why. Look for:
- Features or fixes that belong together
- File moves / renames
- Config changes that support code changes
- Doc updates related to code changes
- Standalone cleanups or refactors

## Step 3: Propose commit groups

Present a numbered plan. Each group should be:
- **A single logical change** — one concern per commit
- **Ordered so the repo builds/works at each step** — dependencies first
- **Small enough to review** — if a group has 10+ files, consider splitting further

Format:

```
Commit 1: <short description>
  - path/to/file.ts
  - path/to/other.ts

Commit 2: <short description>
  - ...
```

Ask: **"Does this grouping look right, or should I adjust?"**

Wait for confirmation or adjustments before proceeding.

## Step 4: Execute commits

### Auto mode

For each group in order:

1. Stage the files: `git add <file1> <file2> ...`
2. Run `git diff --cached --stat` so the user can see what's staged
3. Propose a commit message and ask: **"Commit with this message?"**
4. Wait for confirmation or an edited message
5. Run `git commit -m "<confirmed message>"`
6. Print the commit hash
7. Move to the next group

After all groups are committed, print a summary:
```
Done — N commits created
<hash> <message>
<hash> <message>
...
```

### Review mode

For each group in order:

1. Print which group you're staging (e.g., "**Commit 2/5: Add user auth middleware**")
2. Stage the files: `git add <file1> <file2> ...`
3. Run `git diff --cached --stat` so the user can see what's staged
4. Tell the user: **"Staged. Review and commit when ready, then tell me to continue."**
5. **Stop and wait.** Do not proceed until the user says to continue.

After the user confirms the last group, print:
```
Done — all N groups staged and committed.
```

## Rules

- Never use `git add -A` or `git add .` — always add specific files by path
- If a file appears in multiple logical changes, ask the user which group it belongs to
- If unstaged and staged changes coexist, handle both — mention what was already staged
- Deleted files: use `git rm` or `git add` (both work for tracking deletions)
- Binary files: group with related code changes, note them in the commit description
- Don't modify any files — only stage and (in auto mode) commit
- In auto mode, if `git commit` with no `-m` flag fails (no hook installed), fall back to `git commit -m "<description>"` using the group description
