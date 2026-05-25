# WELIKE Daily Diff

Daily comparison of WELIKE task bitable on Feishu — new tasks, completions, status changes, assignee progress.

## Quick Start

```bash
# Manual diff
python3 ~/.hermes/scripts/welike-daily-diff.py

# Force re-fetch today's snapshot
python3 ~/.hermes/scripts/welike-daily-diff.py --force
```

## Cron

Runs daily at 21:00, auto-delivers diff report to Feishu.

## Snapshot Storage

```
~/.hermes/welike-snapshots/
├── YYYY-MM-DD.txt      # raw lark-cli output
├── YYYY-MM-DD.json     # structured snapshot
└── diff_old_to_new.md  # daily diff report
```
