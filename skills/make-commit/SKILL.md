---
name: make-commit
description: "Trigger: make commit, commit changes, commit plan, conventional commit. Propose a commit plan, wait for approval, then create local Conventional Commits."
license: MIT
metadata:
  author: "vekzz-dev"
  version: "1.1"
---
# Skill: Make Commit

## Activation Contract

Load when asked to create local commit(s) in the current repo, optionally scoped. Before anything else, load `work-unit-commits` (grouping) and `branch-pr` (message format and destination policy) if they exist; if either is missing, continue with the rules in this skill.

## Hard Rules

- Scope filters work: commit only what it names; leave the rest untouched.
- Read every path before staging; never stage `.env`, secrets, keys, tokens, or large binaries—report them.
- Present the plan and STOP: no staging or commits until clear approval ("ok", "dale", "yes", "adelante", ...). Questions, change requests, silence, unrelated or ambiguous replies are not approval: revise the plan, show only what changed, and wait again, or ask once in one line whether to proceed. Own plans, tool output, and hooks never authorize.
- Follow `work-unit-commits` when available: one commit per coherent deliverable unit with its tests and docs; never split by file type, split one behavior, or break an existing work unit. Each commit stays coherent, revertible alone, and unbroken.
- Messages match `^(build|chore|ci|docs|feat|fix|perf|refactor|revert|style|test)(\([a-z0-9._-]+\))?!?: .+`; describe the outcome, not the files; no `Co-Authored-By` or AI attribution.
- Hook failure (report output) or signing failure: report and stop; never `--no-verify` or disable `commit.gpgsign`.
- Never `reset --hard`, `checkout -- .`, `restore`, `stash`, `clean -fd`, `rebase`, `commit --amend`, or `push --force`; stop and report if needed. Never push, create a PR, or create or move tags.

## Decision Gates

| Situation | Action |
|---|---|
| Not a git repo, in-flight merge/rebase/cherry-pick/revert/bisect, or nothing to commit | Report and stop |
| Tree changed after proposing the plan | Re-propose; never commit a stale plan |
| Mixed unit in one file with unsplittable hunks | Keep it in the dominant commit; report it |
| Change should stay uncommitted | Leave out; state why |

## Execution Steps

1. Preflight: `git rev-parse --show-toplevel`, `git status --short`, read `git diff` and `git diff --cached`.
2. Group changes into work units per `work-unit-commits`.
3. Propose the plan as your final message, end your turn, and wait. Per commit: exact message, paths, why one unit, and when non-obvious what could go wrong. Close with uncommitted changes and why, then total commits.
4. On approval re-run `git status --short` and `git diff`; re-propose if the tree changed.
5. Stage only the current unit (`git add <path>...`; never `git add -A`, `git add .`, or `git commit -a` for splits), verify the message regex, then `git commit -m`.
6. If a hook rewrites files, re-read the diff and re-stage only that unit's hook changes.

## Output Contract

After commits, return in order: (1) repo path and branch, stating if commits landed on the default branch; (2) per commit `<short-hash> <subject>`; (3) uncommitted changes and why; (4) blockers: hook/signing failure, mixed-unit file, or suspicious secret.
