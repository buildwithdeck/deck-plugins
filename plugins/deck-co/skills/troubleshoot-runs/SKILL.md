---
name: troubleshoot-runs
description: >
  This skill should be used when a Deck task run failed, is stuck, returned empty or wrong data, or keeps
  asking for MFA: "why did my Deck run fail", "debug this task run", "trun_… failed", "the agent can't log in",
  "results are missing fields", or "my Deck task is stuck in learning". It diagnoses the cause from run
  status, errors and screenshots, and recommends or applies a fix.
metadata:
  version: "0.1.0"
---

# Troubleshoot Deck runs

Follow the rules in the `deck-platform` skill throughout.

## 1. Gather evidence

Get the run ID (`trun_…`) or find the most recent failed runs for the task. For each run, fetch: status, error `type` and `code`, the task and its maturity, the credential and its status, the source, and the run's screenshots or step log if the MCP exposes them. Diagnose from `type` and `code`, not the `message` text.

## 2. Match the symptom

| Symptom | Likely cause | Fix |
|---|---|---|
| Credential `invalid`, login error | Password changed or wrong login | Send a new `create_credential_link`; never collect the password in chat |
| `interaction_required` repeatedly | MFA or security question not answered; prompted max twice per run | Have the user answer via Live View/interaction promptly; consider credential persistence if the source honors saved login |
| Timed out / session closed | Session idle more than 10 minutes, often waiting on MFA | Re-run and answer interactions quickly |
| Completed but fields `null` | Source doesn't show that data, or output schema too source-specific | Confirm on the portal; keep the field optional, or adjust the prompt goal |
| Wrong document or wrong period | Prompt ambiguous about which bill | Make the goal explicit with named inputs ({start_date}, {end_date}) |
| Task stuck in `learning` | Fewer than four successful runs, or task was edited (edits reset maturity) | Run on more verified credentials; avoid unnecessary edits |
| HTTP 429 | Org-wide rate limit | Retry with backoff; spread trigger concurrency |
| Duplicate runs | Retries without idempotency key, or key older than 24 h | Use a fresh idempotency key per logical request |
| Prompt lists click-by-click steps and breaks after a portal redesign | Over-specified prompt | Rewrite as a goal: "Log in and fetch the latest bill." |

If nothing matches, search the `deck-docs` server for the error code.

## 3. Report

Give the user: what happened (one or two sentences), the likely cause, the fix, and whether you applied it. Before editing a live task, warn that edits reset it to `learning`, and ask for confirmation. Offer to re-run once the fix is in place.

If the issue looks like a Deck platform problem (repeated failures across many sources, outages), say so and suggest contacting Deck support with the run IDs.
