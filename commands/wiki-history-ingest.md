---
description: Ingest AI agent conversation history into the Obsidian wiki (claude | codex | hermes | openclaw | copilot)
argument-hint: "<source>"
---

Load and execute the `wiki-history-ingest` skill from `.skills/wiki-history-ingest/SKILL.md`.

It routes to the right sub-ingest based on the source argument (claude, codex, hermes, openclaw, copilot). If no source is given, ask the user which one.

Arguments: $ARGUMENTS
