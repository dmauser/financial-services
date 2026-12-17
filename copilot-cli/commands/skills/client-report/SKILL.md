---
name: client-report
description: Generate professional client-facing performance reports with portfolio returns, allocation breakdowns, and market commentary. Suitable for quarterly or annual distribution. Triggers on "client report", "performance report", "quarterly report for [client]", "generate reports", or "client statement".
source: extensions/financial-services/specialists/meeting-prep-agent/skills/client-report/SKILL.md
trigger: |
  User explicitly invokes /client-report, or asks for the workflow described in extensions/financial-services/specialists/meeting-prep-agent/skills/client-report/SKILL.md.
tags: [command-skill, meeting-prep-agent]
---

# /client-report

Skill wrapper for the `/client-report` slash command (vertical: **meeting-prep-agent**).

The full instructions live in [`extensions/financial-services/specialists/meeting-prep-agent/skills/client-report/SKILL.md`](extensions/financial-services/specialists/meeting-prep-agent/skills/client-report/SKILL.md). On invocation, follow that
file's workflow exactly.

This wrapper is **generated** by `scripts/sync-copilot.py` from
`commands/MAPPING.md`. Do not hand-edit.
