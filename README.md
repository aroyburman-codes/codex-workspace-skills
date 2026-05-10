# Codex Workspace Skills

Portable skills for people using Codex alongside Claude Code, Cursor, Windsurf, or other AI coding agents.

These skills help keep agent context, session memory, handoffs, and instruction files consistent without depending on any private local setup.

## Skills

| Skill | Use For |
|---|---|
| `shared-agent-memory` | Set up or maintain a shared Markdown memory/log layer across AI agents |
| `agent-handoff` | Create concise handoff notes when switching from one agent/session to another |
| `instruction-sync` | Keep `AGENTS.md`, `CLAUDE.md`, and other agent instruction files aligned |

## Installation

Clone this repo and copy the skill folders into your Codex skills directory:

```bash
git clone https://github.com/aroyburman-codes/codex-workspace-skills.git
mkdir -p ~/.codex/skills
cp -R codex-workspace-skills/skills/* ~/.codex/skills/
```

For Claude Code, copy or symlink the same folders into `~/.claude/skills`:

```bash
mkdir -p ~/.claude/skills
cp -R codex-workspace-skills/skills/* ~/.claude/skills/
```

## Suggested Workspace Layout

Use any shared folder that all agents can read and write:

```text
workspace/
  AGENTS.md
  CLAUDE.md
  .agent-memory/
    session-log.md
    handoffs/
    memory/
```

The exact paths are yours. These skills avoid hardcoded local paths.

## Privacy

This repository intentionally contains no personal paths, private project names, machine-specific configuration, credentials, or user-specific memory.

## License

MIT
