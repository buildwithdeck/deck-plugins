---
name: deck-platform
description: >
  This skill should be used when the user works with Deck (deck.co) agents through the Deck MCP server:
  "set up a Deck agent", "create a Deck task", "automate this portal with Deck", "build a workflow in Deck",
  "schedule a Deck trigger", "connect a source", "add a credential", or any request to log into a website
  that has no API and return structured data. It covers Deck's resource model, how to write task prompts and
  schemas, and the rules for credentials, interactions, workflows and triggers.
metadata:
  version: "0.1.0"
---

# Working with Deck

Deck runs browser agents that sign in to websites without public APIs (utility, vendor, billing and carrier portals, government sites), complete a task, and return structured JSON plus any files they captured. Use the `deck` MCP server to manage and run these agents, and the `deck-docs` MCP server to look up anything in Deck's documentation. When unsure how an API field or behavior works, search `deck-docs` before guessing.

## Resource model

Build in this order: **Agent → Source → Credential → Task → Run → Results**.

| Resource | ID prefix | What it is |
|---|---|---|
| Agent | `agt_` | A worker scoped to one use case (e.g. "Bill Fetch"), not one website |
| Source | `src_` | A website or portal the agent signs in to |
| Credential | `cred_` | A user's login for a source, stored in Deck's Credential Vault |
| Task | `task_` | Plain-language goal plus input and output JSON schemas |
| Task run | `trun_` | One execution of a task against one credential |
| Session | `sess_` | The browser session a run uses; closes after 10 idle minutes |
| Workflow / run | `wf_` / `wrun_` | Chained tasks where later steps read earlier outputs |
| Trigger | `trg_` | A cron schedule that runs a task or workflow across credentials |

Statuses to recognize:
- **Task run:** `queued`, `running`, `completed`, `failed`, `interaction_required` (also handle `canceled`)
- **Task maturity:** `learning` → `test` → `live` (live after four successful runs; any edit to the task resets it to `learning`)
- **Credential:** `unverified`, `verified`, `invalid`, `deleted`

## Hard rules

1. **Never ask for, accept, echo or store a password, MFA code or security answer in the chat.** Collect credentials with the Deck MCP `create_credential_link` tool and give the user the link to enter them in Deck's secure form. If the user pastes a password, tell them not to and use a credential link instead.
2. **Do not automate bank or financial-institution portals.** Deck does not support banking portals. Decline politely and suggest an official bank API or aggregator instead.
3. Only automate accounts the user owns or is authorized to access.
4. Confirm with the user before any run that **writes** to a portal (submitting a form, paying, changing account details). Read-only fetches can run once the user has asked for them.
5. Never hardcode source IDs or credential values into task prompts.

## Writing good tasks

- **State the goal, not the clicks.** Good: "Log in and fetch the latest bill." Bad: "Click Sign in, type the email, open the Billing tab…" Agents adapt to redesigns when given goals.
- **Reference inputs by name:** "Download bills between {start_date} and {end_date}."
- **Mention source-specific fields only as conditions:** "If the login asks for a customer number, use the account_number source field."
- **Name agents and tasks after the use case** ("Hotel Reservations", not "Hilton Reservations"), unless a task is truly built for one source ("Fetch latest bill (ConEdison)").
- **Keep schemas generic.** Input schemas hold only values that change between runs (login fields are stripped automatically). Output schemas hold no source-specific fields; optional fields return `null` when a source lacks the data.
- After creating or editing a task, run it on real credentials until it reaches at least `test` maturity before calling it done.

## Choosing the right construct

- One action → a **task**. Steps where one output feeds the next → a **workflow** (first-step input is fixed across credentials).
- One-off run → run the task directly. Recurring runs across many credentials → a **trigger** instead of an external cron. Missed trigger fires are not backfilled.
- The user or end user enters the login → **credential link**. The user already holds credentials in their own system → store directly through the API, never through the chat.

## Running and waiting

Runs are asynchronous. Start a run, tell the user it is running, then check its status with the run lookup tool at sensible intervals. Do not loop on rapid status checks. In production apps, recommend webhooks/event destinations rather than polling.

When a run reaches `interaction_required`, the source is asking for MFA or a security question. Tell the user exactly what is being asked and point them to answer it in Deck (Live View or the interaction prompt). Each interaction type is prompted at most twice per run.

## Presenting results

- Summarize the structured output in a short table (vendor, account last 4, amount, due date, status, etc.).
- Mask account numbers to the last four digits.
- List captured documents with their names and how to download them; do not paste raw document contents unless asked.

## More detail

Read `references/gotchas.md` before building workflows, triggers, or anything at scale. Search `deck-docs` for API fields, pagination, idempotency, webhooks and error codes.
