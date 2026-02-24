---
title: Architecture
description: Overview of project structure and design decisions
tags:
  - architecture
---

# Architecture

## Project Structure

```
init/
├── inbox/     - Incoming files and notes
├── local/     - Local-only files (not tracked)
├── wiki/      - GitHub Wiki (submodule)
└── Claude.md  - Claude Code configuration
```

## Design Decisions

- `inbox/` acts as a drop zone for unprocessed items
- `local/` is gitignored for machine-specific files
- Wiki is connected as a submodule for in-repo editing

See [[Contributing]] for how to work with this structure.
