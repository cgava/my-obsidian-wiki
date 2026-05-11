---
description: Answer a question by searching the compiled Obsidian wiki
argument-hint: "<question>"
---

Load and execute the `wiki-query` skill from `.skills/wiki-query/SKILL.md`.

Scans titles, tags, and frontmatter summaries first; only opens page bodies when needed. Returns a synthesized answer with `[[wikilink]]` citations.

Question: $ARGUMENTS
