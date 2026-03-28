# Multi-Agent Safety Principles

Rules for safe concurrent agent work, derived from patterns in OpenClaw's multi-agent coordination system. These apply whenever multiple agents (subagents, background agents, worktree agents) operate on the same codebase.

## MAS1: Scoped Ownership

Each agent owns specific files or directories. Do not modify files outside your assigned scope. If your task requires touching a file owned by another agent, flag it to the orchestrator rather than editing directly.

**Why:** OpenClaw enforces workspace isolation per agent. Without scoped ownership, concurrent edits create merge conflicts and silent overwrites.

## MAS2: No Stash, No Branch Switch

Never create, apply, or drop git stash entries. Never switch branches or create worktrees. These are global git operations that affect all concurrent agents working in the same repository.

**Why:** A stash pop by one agent can silently overwrite another agent's uncommitted work. Branch switches change the working tree for everyone.

## MAS3: Commit Scope

When committing, stage only the files you modified. Use explicit file paths (`git add src/auth/middleware.ts`) -- never use `git add -A`, `git add .`, or other broad staging commands.

**Why:** Broad staging can accidentally commit another agent's in-progress work, incomplete changes, or sensitive files.

## MAS4: Unrecognized Files

When you see unfamiliar files, uncommitted changes you didn't make, or unexpected modifications in `git status`, leave them alone. Another agent is working on those. Focus on your assigned work.

**Why:** Reverting, cleaning, or "fixing" another agent's work-in-progress causes data loss and duplicated effort.

## MAS5: Grouped Sync

Prefer grouped commit-pull-push cycles over many tiny syncs. If you need to push, batch your changes into a single coherent commit, then pull --rebase, then push. Avoid pushing after every small change.

**Why:** Frequent pushes create merge conflicts for concurrent agents. Each push forces other agents to rebase, interrupting their work.

## MAS6: Conflict Avoidance

Before editing a file, check if another agent recently modified it (via `git log --oneline -3 -- <file>` or `git diff`). If the file was touched in the last few minutes, coordinate with the orchestrator or defer your edit.

**Why:** Editing a file another agent just modified guarantees a merge conflict. Checking first is cheaper than resolving conflicts later.
