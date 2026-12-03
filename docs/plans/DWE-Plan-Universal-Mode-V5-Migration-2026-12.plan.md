---
title: Plan - Feature: Universal Mode V5 Migration
ticket: local://DWE:DWE-Plan-Universal-Mode-V5-Migration-2026-12
status: in-progress
priority: 
state: 
due: 
appetite: S
version: 
impact: 
dependsOn: 
devTicketKey: DWE:DWE-Plan-Universal-Mode-V5-Migration-2026-12
agent: Codex
branch: codex/universal-mode-v5-migration
worktree: wt-d1-Durable-Workflow-Engine
startedAt: 2026-12-03
---
# Universal Mode V5 Migration



## Summary

Migrate from vendored scripts/skills to Universal adw + adw-mcp mode with V5 HARD STOPS and Cursor/Copilot bridges.

## Context

None noted.

## Open questions

None

## Acceptance criteria

- [x] Migrated to Universal mode verified: sync.mjs --universal --ensure-bridges applied; ticket.config.json preserved
- [x] AGENTS.md includes HARD STOPS and response-style verified: sync.mjs --universal --ensure-bridges applied; ticket.config.json preserved
- [x] Cursor and Copilot bridges synced verified: sync.mjs --universal --ensure-bridges applied; ticket.config.json preserved

## Steps

- [x] Run sync.mjs --universal --ensure-bridges verified: completed
- [x] Verify config and synced files verified: completed

## Risks

None noted.

## Out of scope

None noted.

## Notes

<Discoveries and decisions during implementation, including Aaron's plan approval.>

## Progress log

<!-- One line per session/review, added with `ticket.mjs log` or `ticket.mjs review` -->
