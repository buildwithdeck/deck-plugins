---
name: fetch-bills
description: >
  This skill should be used when the user wants to pull bills, invoices or statements from a vendor,
  utility, telecom, insurance or SaaS billing portal with Deck: "fetch my latest bill from Con Edison",
  "get last month's invoices from our vendors", "download my utility bills", "set up monthly bill fetching",
  or "pull invoice data into a table". It walks through connecting the portal, running the fetch,
  handling MFA, and returning structured invoice data and the original files.
metadata:
  version: "0.1.0"
---

# Fetch bills with Deck

Follow the rules in the `deck-platform` skill throughout, especially: never take passwords in chat, and never automate bank portals.

## 1. Scope the request

Establish, asking only for what is missing:
- Which portal(s) (vendor or utility name, or login URL)
- Which bills: latest only, or a date range ({start_date}–{end_date})
- What output: structured data only, original PDFs, or both
- One-off or recurring (e.g. monthly)

If a portal is a bank or credit-union site, stop and explain Deck does not automate banking portals.

## 2. Reuse before creating

List existing agents, tasks, sources and credentials in the user's Deck organization. Prefer an existing bill-fetch agent and task (e.g. "Bill Fetch" / "Fetch latest bill") and an existing `verified` credential for the portal. Create new resources only when nothing fits.

## 3. Connect the portal

If there is no verified credential for the source:
1. Find or create the source for the portal.
2. Call `create_credential_link` and give the user the link. Explain they enter their login in Deck's secure form, not in the chat.
3. Wait for the user to confirm they finished, then check the credential status is `verified`. If `invalid`, ask them to retry the link.

## 4. Set up the task (only if none exists)

Create a task with a goal-based prompt and a generic output schema. Default prompt:

> Log in and fetch the latest bill. If a date range is given, fetch every bill issued between {start_date} and {end_date}. Download the original bill document for each.

Default output fields per bill: `vendor`, `account_number_last4`, `bill_date`, `billing_period` (start, end), `amount_due`, `currency`, `due_date`, `status` (paid/unpaid), `line_items` (optional), `document` (captured file reference). Leave fields optional so sources lacking them return `null`.

## 5. Run and monitor

Start the run for each credential and tell the user it is running and roughly what happens next. Check status at reasonable intervals instead of in a tight loop.

- `interaction_required`: tell the user what the portal is asking (e.g. a texted code) and how to answer it in Deck.
- `failed`: switch to the `troubleshoot-runs` skill.
- `completed`: go to step 6.

## 6. Return results

- Present a table: vendor, account (last 4), bill date, amount due, due date, status.
- Flag anything notable: unpaid bills past due, amounts far from the previous bill, missing documents.
- List captured documents and how to download them.
- If the user wants a file, offer CSV/spreadsheet output of the table.

## 7. Make it recurring (if asked)

Create a trigger on the task with a cron schedule (e.g. the 3rd of each month) across the relevant credentials. Remind the user missed fires are not backfilled and suggest an event destination (webhook) so results land in their system automatically.
