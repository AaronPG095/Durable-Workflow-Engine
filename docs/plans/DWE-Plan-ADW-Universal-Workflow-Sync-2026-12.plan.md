---
title: Plan - Feature: ADW Universal Workflow Sync
ticket: local://DWE:DWE-Plan-ADW-Universal-Workflow-Sync-2026-12
status: in-progress
priority: 
state: 
due: 
appetite: 
version: 
impact: 
dependsOn: 
devTicketKey: DWE:DWE-Plan-ADW-Universal-Workflow-Sync-2026-12
agent: Gemini
branch: chore/adw-universal-sync
worktree: Durable-Workflow-Engine
startedAt: 2026-12-21
---
# ADW Universal Workflow Sync

## Summary

Sync universal ADW workflow files from `AI-Dev-Workflow` @ `4edeab1` so this repository stays aligned with the canonical workflow and zero vendored drift remains.

## Context

Synced files in `Durable-Workflow-Engine`:
- `M AGENTS.md`
- `?? .cursor/`
- `?? .github/copilot-instructions.md`

## Open questions

None

## Acceptance criteria

- [x] AC1: Managed universal workflow files match AI-Dev-Workflow @ 4edeab1 with sync.mjs --universal --check exit 0 and doctor --compact clean. verified: cmd: sync.mjs --universal --check exit 0; doctor --compact clean

## Steps

- [x] Apply universal workflow sync from AI-Dev-Workflow @ 4edeab1 and verify with sync.mjs --universal --check and doctor --compact (AC1)
- [x] Complete independent review --codex, check, and merge (AC1)

## Risks

Minimal risk: workflow-only sync preserving local configuration and application code.

## Out of scope

Application code changes or unrelated repository edits.

## Notes

> User approval (2026-12-21): "A" + "Commit merge do any remaining stuff that needs to be done there"

## Progress log

<!-- One line per session/review, added with `ticket.mjs log` or `ticket.mjs review` -->
