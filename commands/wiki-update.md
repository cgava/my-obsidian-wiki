---
description: Sync the current project's knowledge into the Obsidian wiki
---

Load and execute the `wiki-update` skill from `.skills/wiki-update/SKILL.md`.

Scans the current project (README, source, git log, package metadata), distills architecture / decisions / patterns, and writes to `$VAULT/projects/<project-name>.md` with cross-links. On repeat runs, only processes the delta since `last_commit_synced`.

Hint (optional scope): $ARGUMENTS
