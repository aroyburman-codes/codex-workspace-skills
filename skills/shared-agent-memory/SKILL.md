---
name: shared-agent-memory
description: Set up or maintain a portable Markdown memory and session-log layer shared across Codex, Claude Code, Cursor, Windsurf, and other AI coding agents. Use when the user wants agents to be interchangeable, preserve context across sessions, record handoffs, or avoid tool-specific memory silos.
---

# Shared Agent Memory

Use this skill when a workspace needs durable, tool-agnostic context that any AI agent can read and update.

## Goal

Create one shared memory layer in plain Markdown:

```text
.agent-memory/
  README.md
  session-log.md
  memory/
    MEMORY.md
    flagged_user.md
    flagged_feedback.md
    flagged_project.md
    flagged_reference.md
  handoffs/
```

Agents may still keep local logs in their own home directories, but durable workspace context should live in `.agent-memory/` or another shared folder the user chooses.

## Workflow

1. Locate the workspace root.
2. Check for agent instruction files: `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `GEMINI.md`, `WARP.md`, or equivalent.
3. If no shared memory folder exists, propose `.agent-memory/` unless the user already has a preferred shared path.
4. Create or update:
   - `.agent-memory/README.md`
   - `.agent-memory/session-log.md`
   - `.agent-memory/memory/MEMORY.md`
   - `.agent-memory/handoffs/`
5. Add short instructions to each agent instruction file telling agents to read the shared session log and memory before substantive work.
6. After significant work, append a session summary or handoff note.

## Session Log Format

Append newest entries at the top:

```markdown
## YYYY-MM-DD HH:MM - agent-name - short-topic

**Workspace:** path-or-project-name
**Session ID:** optional-id

### User Goal
- What the user asked for.

### Actions
- What the agent did.

### Artifacts
- Files, docs, links, commits, or generated outputs.

### Decisions
- Durable decisions or preferences.

### Follow-Ups
- Open questions or next steps.
```

## Memory Rules

Only write durable facts that will help future sessions:

- user preferences that are stable
- project goals, constraints, or deadlines
- decisions made during the work
- useful references or canonical docs
- recurring workflow corrections

Do not write:

- secrets, tokens, or credentials
- private personal details unless the user explicitly wants them stored
- noisy session chatter
- facts that are already obvious from checked-in code
- temporary debugging guesses

## Startup Snippet

Add a concise version of this to each agent instruction file:

```markdown
## Shared Agent Memory

Before substantive work, read `.agent-memory/session-log.md` and `.agent-memory/memory/MEMORY.md` if they exist. For named projects, also read the relevant project context or README.

After significant work, append a short summary to `.agent-memory/session-log.md`. Store durable cross-session facts in `.agent-memory/memory/`, using flagged files for candidates that need review.
```

## Hook Guidance

Prefer hooks when the agent supports them:

- session start: read or inject recent memory
- prompt submit: update pane/session title if desired
- stop/session end: append a session summary

Keep hooks non-destructive and fast. If a hook can run multiple times for the same session, make it idempotent by replacing the prior entry for that session ID.

