---
name: agent-handoff
description: Create a concise handoff note when switching between Codex, Claude Code, Cursor, Windsurf, or another AI agent. Use when the user wants another agent or a future session to continue work with minimal context loss.
---

# Agent Handoff

Use this skill before switching agents, pausing a task, ending a long session, or handing work from one model/tool to another.

## Output Location

Prefer a shared folder:

```text
.agent-memory/handoffs/YYYY-MM-DD--short-topic.md
```

If the workspace already has a session-log or planning folder, use the existing convention.

## Handoff Note Template

```markdown
# Handoff: short topic

**Date:** YYYY-MM-DD
**From:** current-agent
**To:** next-agent-or-future-session
**Workspace:** project-or-repo

## User Goal

One or two sentences describing what the user wanted.

## Current State

- What is done.
- What is partially done.
- What is not started.

## Key Context

- Important constraints.
- Relevant files, docs, branches, issues, or links.
- Decisions already made.

## Changed Artifacts

- `path/to/file` - what changed
- `path/to/output` - what was generated

## Validation

- Commands run and outcomes.
- Checks not run and why.

## Risks

- Known uncertainty, brittle assumptions, or possible conflicts.

## Next Best Action

The next agent should do this first:

1. Concrete next step.
2. Concrete follow-up.
3. Stop condition or success criteria.
```

## Workflow

1. Read recent session notes if available.
2. Inspect changed files or generated artifacts before summarizing.
3. Write the handoff note in plain Markdown.
4. Link the handoff from `.agent-memory/session-log.md` if that file exists.
5. Keep the note specific enough that a fresh agent can continue without reading the full prior transcript.

## Quality Bar

A good handoff is:

- concrete: file paths and commands, not vague summaries
- current: describes actual workspace state, not intended work
- bounded: names the next action and stop condition
- privacy-safe: excludes secrets, credentials, private personal details, and irrelevant chat

## Agent-Specific Notes

- For Codex: include test commands, sandbox or permission blockers, and files changed.
- For Claude Code: include transcript/session IDs only if useful and non-sensitive.
- For GitHub agents: include branch, commit, PR, issue, and CI state.

