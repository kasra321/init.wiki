---
title: Contributing
description: Guidelines for editing the wiki and project conventions
tags:
  - contributing
created: "2025-02-23"
---

# Contributing

## Wiki Edits

Edit files in the `wiki/` folder, then push:

```bash
git -C wiki add . && git -C wiki commit -m "update wiki" && git -C wiki push
```

Then update the submodule reference in the main repo:

```bash
git add wiki && git commit -m "update wiki reference"
```

## Conventions

- All pages must have YAML frontmatter (title, description, tags, created)
- Use `[[wikilinks]]` to link between pages
- Filenames use hyphens: `My-Page.md` renders as "My Page"
- Use existing tags before creating new ones
- Keep pages focused on a single topic

## Questions?

Start with [[Getting Started]] or check the [[Architecture]] overview.
