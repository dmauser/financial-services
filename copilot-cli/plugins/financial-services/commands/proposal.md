---
name: proposal
description: Create professional investment proposals for prospective clients. Covers the firm's approach, proposed allocation, expected outcomes, and fee structure. Use when pitching new clients or presenting a new investment strategy. Triggers on "investment proposal", "prospect presentation", "pitch new client", "proposal for [client]", or "new client presentation".
source: extensions/financial-services/specialists/meeting-prep-agent/skills/investment-proposal/SKILL.md
trigger: |
  User explicitly invokes /proposal, or asks for the workflow described in extensions/financial-services/specialists/meeting-prep-agent/skills/investment-proposal/SKILL.md.
tags: [command-skill, meeting-prep-agent]
---

# /proposal

Skill wrapper for the `/proposal` slash command (vertical: **meeting-prep-agent**).

The full instructions live in [`extensions/financial-services/specialists/meeting-prep-agent/skills/investment-proposal/SKILL.md`](extensions/financial-services/specialists/meeting-prep-agent/skills/investment-proposal/SKILL.md). On invocation, follow that
file's workflow exactly.

This wrapper is **generated** by `scripts/sync-copilot.py` from
`commands/MAPPING.md`. Do not hand-edit.
