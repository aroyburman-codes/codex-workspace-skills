---
name: instruction-sync
description: Audit and synchronize agent instruction files such as AGENTS.md, CLAUDE.md, GEMINI.md, .cursorrules, and shared rules files. Use when users run multiple AI coding agents in the same workspace and want one source of truth without instruction drift.
---

# Instruction Sync

Use this skill when a workspace has multiple agent instruction files and the user wants them aligned.

## Supported Files

Common instruction files:

- `AGENTS.md` - Codex and many agentic coding tools
- `CLAUDE.md` - Claude Code
- `GEMINI.md` - Gemini CLI
- `.cursorrules` or `.cursor/rules/*` - Cursor
- `WARP.md` - Warp
- `CONTRIBUTING.md`, `DEVELOPMENT.md`, or `docs/agent-rules.md` - shared human/agent rules

## Recommended Pattern

Use one shared source of truth plus thin adapter files:

```text
agent-rules.md        # shared rules
AGENTS.md            # Codex adapter: points to shared rules + Codex-specific notes
CLAUDE.md            # Claude adapter: points to shared rules + Claude-specific notes
```

Avoid copying long duplicated instructions into every file. Duplication drifts.

## Audit Workflow

1. List all instruction files in the workspace.
2. Identify:
   - shared rules
   - agent-specific rules
   - duplicated sections
   - conflicting instructions
   - stale paths or commands
3. Recommend a source-of-truth structure.
4. Edit only the minimum needed files.
5. Preserve genuinely agent-specific behavior.

## Sync Rules

Keep shared rules in a common file when possible:

- project overview
- build/test/lint commands
- coding style
- security constraints
- session logging and memory policy
- artifact and handoff conventions

Keep agent-specific rules in the adapter files:

- how that agent discovers instructions
- hook setup
- approval/sandbox behavior
- tool-specific limitations
- model-specific delegation rules

## Conflict Checklist

Look for:

- different test commands across files
- different source-of-truth paths
- one agent told to use memory while another is not
- one agent allowed destructive commands that another forbids
- stale personal paths or machine-specific assumptions
- references to tools that are not installed
- private data accidentally included in public instruction files

## Privacy Checklist

Before publishing instruction files or skills, remove:

- absolute personal home paths
- email addresses, phone numbers, addresses, and account IDs
- private project names unless intentionally public
- proprietary docs, internal links, credentials, tokens, cookies, and API keys
- personal memory that should not leave the local workspace

## Adapter Snippet

Use a concise adapter when an agent-specific file needs to point to shared rules:

```markdown
# Agent Instructions

Read `agent-rules.md` first. It is the shared source of truth for this workspace.

This file contains only agent-specific behavior:
- how this agent handles memory
- how this agent runs hooks
- how this agent should ask for approvals
```

