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
reviewRole: reviewer
reviewAdapter: codex-exec
reviewRevision: 98a6d7e997268b55be4a1ca5f2307d8e30cd5aa0
reviewRequestedModel: gpt-6.3-astra
reviewRequestedReasoning: medium
reviewObservedModel: null
reviewObservedReasoning: null
reviewObservedStatus: unavailable
reviewObservedSource: codex-exec
reviewedBy: Codex
reviewVerdict: pass
reviewSession: 01a2bd1a-c49e-7421-8ac5-a4f76d746678
reviewProvenance: session-id
reviewTestDropReason: Removed vendored scripts/ticket.test.mjs during ADW universal-mode migration; canonical suite runs in AI-Dev-Workflow.
baseBranch: main
reviewFingerprint: 12a109578677ffe699cad42e918d33cab0365fbedef5e0d73b596926fc513acd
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
- 2026-12-21 09:19 UTC, Codex (review: block): The universal migration leaves active workflow and hook references to the deleted CLI. Migrate or remove those callers before merging. (model: gpt-6.3-astra)
- 2026-12-28 14:44 UTC, Codex (review: pass): Migrated ticket-done.yml to reusable-ticket-done.yml@main and deleted obsolete vendored scripts; zero remaining executable ticket.mjs references. [reviewer: 01a2bd1a-c49e-7421-8ac5-a4f76d746678] [test-drop: Removed vendored scripts/ticket.test.mjs during ADW universal-mode migration; canonical suite runs in AI-Dev-Workflow.]
