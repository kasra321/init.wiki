---
title: Getting Started
description: Setup instructions and first steps for the init project
tags:
  - setup
created: "2025-02-23"
---

# Getting Started

## Prerequisites

- Python 3.11+
- [uv](https://docs.astral.sh/uv/) for package management
- Node 22+ for MCP servers
- Git
- [Obsidian](https://obsidian.md/) (optional, for wiki editing)

## Setup

```bash
git clone --recurse-submodules https://github.com/kasra321/init.git
cd init
export GITHUB_TOKEN=your_token_here
```

## Obsidian

Open `wiki/` as an Obsidian vault. Install the community plugins listed in `community-plugins.json`:
- **figma-embed** — Figma design embeds
- **dataview** — query and visualize frontmatter
- **juggl** — nested/hierarchical graph view

## Next Steps

Check out the [[Architecture]] page to understand how the project is organized.
