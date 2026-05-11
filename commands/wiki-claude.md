---
description: Targeted ingest from your Claude conversation history (optionally filtered by topic)
argument-hint: "[topic]"
---

Load and execute the `wiki-agent` skill from `.skills/wiki-agent/SKILL.md` with source preset to `claude`.

If a topic is provided, the skill restricts the search to sessions matching it before distilling.

Topic: $ARGUMENTS
