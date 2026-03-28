# Memory Architecture Principles

A three-tier memory system for Claude Code, inspired by OpenClaw's workspace-scoped memory, daily logs, and cross-scope retrieval.

## MEM1: Three Tiers

Memory is organized into three tiers with distinct lifespans and scopes:

- **Global** (`~/.claude/projects/-Users-<user>/memory/`) -- user identity, learned routines, preferences, cross-project knowledge. Loaded in every session started from the home directory.
- **Project-local** (`~/.claude/projects/<project-path>/memory/`) -- task state, handoffs, evaluations, architecture decisions. Loaded only when working in that project.
- **Daily log** (`<project-memory>/daily/YYYY-MM-DD.md`) -- ephemeral events for day-to-day continuity. Read today + yesterday at session start.

**Why:** Different information has different lifespans. A user's preferred coding style lasts years (global). A refactoring decision lasts months (project-local). What files you touched this morning lasts hours (daily log). Storing everything at one tier either loses context or creates noise.

## MEM2: Write to the Right Tier

Before saving memory, ask two questions:

1. "Will this matter in a different project?" -- If yes, write to **global** memory.
2. "Will this matter next month?" -- If yes, write to **project-local** memory. If no, write to the **daily log**.

Examples:
- "User prefers functional style over OOP" -- **Global**
- "Decided to use JWT instead of session cookies for auth" -- **Project-local**
- "Fixed flaky test in auth.test.ts by increasing timeout" -- **Daily log**

## MEM3: Daily Logs Are Ephemeral

Daily logs provide continuity between sessions on the same day and across consecutive days. They are NOT long-term memory.

- Read today + yesterday at session start
- Append events during the session (one line per event, timestamped)
- Promote important insights to proper memory files if they have lasting value
- Do not rely on daily logs older than 2 days -- they exist for context, not recall

**Why:** OpenClaw reads today + yesterday and treats older daily notes as searchable archives. The daily log should be lightweight and disposable -- a scratchpad, not a database.

## MEM4: Cross-Project Search

When a question spans projects ("what did I work on this week?", "have I used this pattern before?"), search memory across projects by reading MEMORY.md index files from multiple project directories.

Steps:
1. List directories under `~/.claude/projects/*/memory/`
2. Read each project's `MEMORY.md` index (just the index, not all memory files)
3. Follow references to relevant memory files in the projects that match

**Why:** Users work across multiple projects. Without cross-project search, Claude can only recall what happened in the current project -- missing important context from related work.

## MEM5: No Duplication

Never store the same information in multiple tiers. If a fact belongs in global memory, do not also write it to project-local memory. Instead, reference by file path.

Bad: Writing "user prefers TypeScript" in both global and project-local memory.
Good: Writing it once in global memory and referencing it from project memory if needed.

**Why:** Duplicate memories diverge over time as one copy is updated and the other isn't. This creates contradictions that erode trust in the memory system.

## MEM6: Pre-Compaction Flush

Before context compression (when the conversation approaches token limits), save critical state:

1. **Daily log** -- what happened in this session (ephemeral events, files touched)
2. **Project-local memory** -- if any decisions or discoveries have lasting value
3. **Handoff file** -- if mid-task, write a structured handoff for session continuity

This ensures no critical context is lost when the conversation is compressed.

**Why:** OpenClaw triggers an automatic "memory flush" turn before compaction. Claude Code's context compression can lose details that seemed important mid-conversation. Proactive flushing preserves what matters.
