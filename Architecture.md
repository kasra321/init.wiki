---
title: Architecture
description: Overview of project structure and design decisions
tags:
  - architecture
created: "2025-02-23"
---

# Architecture

## Project Structure

```
init/
├── .claude/settings.json   - Claude Code permissions
├── .mcp.json               - MCP server config (GitHub, Fetch, Memory, Sequential Thinking)
├── Claude.md               - Agent instructions and wiki conventions
├── local/                  - Untracked scratch space
├── wiki/                   - GitHub Wiki (submodule + Obsidian vault)
│   └── .obsidian/          - Shared vault settings
└── readme.md
```

## Design Decisions

- `local/` is gitignored for machine-specific files and scratch work
- Wiki is a git submodule — editable in-repo or via Obsidian
- `.obsidian/` lives inside `wiki/` so the vault is self-contained and portable
- MCP servers provide GitHub integration, web fetching, persistent memory, and structured reasoning

See [[Contributing]] for how to work with this structure.
