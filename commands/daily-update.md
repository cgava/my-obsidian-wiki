---
description: Run the daily wiki maintenance cycle — source freshness, index, hot.md
---

Load and execute the `daily-update` skill from `.skills/daily-update/SKILL.md`.

Checks every registered source for changes, ingests deltas, refreshes the index, regenerates `hot.md`, and logs the run.

Arguments (optional flags like --dry-run, --install-cron): $ARGUMENTS
