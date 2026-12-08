---
name: deck
description: Use when building agents that automate web-based tasks, collecting
  credentials from users, running tasks against websites without APIs, chaining
  tasks into workflows, scheduling automated runs, or handling MFA and
  verification prompts during execution.
metadata:
  version: "1.0"
---

# Deck Skill

## Product summary

Deck is an agent platform that automates web-based tasks by signing into websites and services on behalf of users. Agents operate websites like humans—clicking, typing, reading, extracting data—and return structured JSON output. Use Deck when you need to automate services that lack APIs.

**Key files and commands:**
- API base URL: `https://api.deck.co/v2`
- CLI: `npx @deckco/cli init` (sets up local MCP server and organization)
- Configuration: `.deck/project.json` (project link), `.env` (API key)
- Core resources: agents (workers), sources (websites), credentials (auth), tasks (work definitions), task runs (executions), workflows (chained tasks), triggers (schedules)

**Primary docs:** https://docs.deck.co

## Using Deck from this plugin

The `deck` MCP server is already connected through this plugin. The user signs in with their Deck account, so do not ask for an API key or run `deck init`. Use the MCP tools for the actions below, and use the `deck-docs` MCP server to look anything up in Deck's documentation. To collect a login, use `create_credential_link`, and never ask for passwords or MFA codes in the chat.

## When to use

Reach for Deck when:
- Building agents that need to log into websites and perform actions (fetch data, submit forms, make payments)
- Collecting and securely storing user credentials without handling passwords directly
- Automating multi-step workflows where later steps depend on earlier outputs
- Scheduling recurring tasks across many user credentials
- Handling MFA codes, security questions, or other mid-execution verification prompts
- Extracting structured data from websites that don't have APIs
- Running tasks in parallel across multiple credentials or sources

Do not use Deck for: services with public APIs (use direct API calls instead), real-time streaming, or tasks that don't involve web interaction.

## Quick reference

### Core workflow
1. Create an agent (scoped to a use case, e.g., "Hotel Reservations")
2. Create a task (define prompt, input schema, output schema)
3. Add a source (website URL)
4. Store credentials (optional, for authenticated sources)
5. Run the task (provide input, get structured output)

### Resource ID prefixes
| Prefix | Resource |
|--------|----------|
| `agt_` | Agent |
| `src_` | Source |
| `cred_` | Credential |
| `task_` | Task |
| `trun_` | Task run |
| `sess_` | Session |
| `wflo_` | Workflow |
| `wrun_` | Workflow run |
| `trg_` | Trigger |

### Authentication methods
| Method | Use case |
|--------|----------|
| `username_password` | Standard login |
| `username` | Email/username only (code sent via email) |
| `source_fields` | Custom fields only (no username/password) |
| `google_sso` | Google Account sign-in |
| `apple_sso` | Apple Account sign-in |
| `none` | Public sources or user linking |

### CLI essentials
```bash
deck init                          # Set up project and org
deck agents create --input '{...}' # Create agent
deck tasks create --input @task.json # Create task
deck tasks run task_id --wait      # Run task and wait for result
deck credentials create --link     # Collect credentials from user
deck workflows create --input '{...}' # Create workflow
deck task-runs watch trun_id       # Monitor a run
```

### API essentials
```bash
# All requests require Authorization: Bearer sk_live_your_key_here
curl https://api.deck.co/v2/test -H "Authorization: Bearer sk_live_..."

# Create agent
POST /v2/agents
{ "name": "Hotel Reservations", "description": "..." }

# Create task
POST /v2/tasks
{ "name": "Fetch Reservations", "agent_id": "agt_...", "prompt": "...", 
  "input_schema": {...}, "output_schema": {...} }

# Run task
POST /v2/tasks/{task_id}/run
{ "credential_id": "cred_...", "input": {...} }

# Get task run
GET /v2/task-runs/{task_run_id}
```

## Decision guidance

### When to use task vs. workflow
| Scenario | Use |
|----------|-----|
| Single action (fetch data, submit form) | Task |
| Multi-step process where later steps read earlier outputs | Workflow |
| Conditional logic (if price dropped, rebook) | Workflow with `if` conditions |
| Loop over items (process each reservation) | Workflow with `for_each` |

### When to use credential vs. session
| Scenario | Use |
|----------|-----|
| Reuse login across multiple runs for same user | Credential (stored in vault) |
| Run multiple tasks in same browser without re-login | Session (temporary, 10-min timeout) |
| Batch runs on same credential | Enable queueing (runs one at a time) |
| Parallel runs on different credentials | Disable queueing per credential |

### When to use CLI vs. API vs. MCP server
| Tool | When |
|------|------|
| CLI (`deck` command) | Local development, debugging, CI/CD scripts |
| REST API | Production integrations, backend services |
| MCP server | Coding agents (Claude, Cursor, etc.) |

## Workflow

### Typical task setup
1. **Define the agent** — Create an agent scoped to one use case (e.g., "Hotel Reservations", not "Hilton Reservations"). The same agent runs against every source.
2. **Write the task prompt** — Describe the goal, not the steps. Bad: "Click login, enter username, click submit." Good: "Log in and fetch my latest bill."
3. **Design input schema** — Only include fields that change between runs. Never include username/password (those go on credentials). Keep it source-agnostic.
4. **Design output schema** — Define the JSON structure you want back. Fields may be `null` if the source doesn't have them. Don't include file names (use storage for that).
5. **Add sources** — Create a source for each website (Hilton, Marriott, etc.). The same task runs on all of them.
6. **Store credentials** — For authenticated sources, create a credential with `auth_method` and `auth_credentials`. Deck vaults the secrets.
7. **Run the task** — Call `POST /v2/tasks/{task_id}/run` with `credential_id` and `input`. Get back `status: queued` immediately.
8. **Poll or subscribe** — Poll `GET /v2/task-runs/{task_run_id}` every 5 seconds, or subscribe to `task_run.completed` events.

### Typical workflow setup
1. **Create the workflow** — Define steps as an ordered array. Each step references a task by `task_id`.
2. **Wire outputs to inputs** — Use `{{ steps.step_name.output.field }}` to pass data between steps.
3. **Add conditions** — Use `if` to skip steps conditionally (e.g., `if: "steps.check_price.output.price_dropped == true"`).
4. **Add loops** — Use `for_each` to iterate over arrays from earlier steps.
5. **Run the workflow** — Call `POST /v2/workflows/{workflow_id}/run` with per-step credentials and input overrides.
6. **Read the result** — Fetch `GET /v2/workflow-runs/{workflow_run_id}` to see each step's status, output, and errors.

### Handling interactions (MFA, security questions)
1. **Detect** — Task run enters `interaction_required` status.
2. **Fetch** — Get the run with `GET /v2/task-runs/{task_run_id}` to see the `interaction` object (type, prompt, methods).
3. **Collect** — Ask your user for the code, answer, or other input.
4. **Submit** — Call `POST /v2/task-runs/{task_run_id}/interaction` with the response.
5. **Resume** — The agent continues from where it paused.

Alternatively, enable managed interactions on the credential to have Deck answer security questions automatically.

## Common gotchas

- **Task prompts are too detailed.** Don't write step-by-step navigation instructions. The agent has built-in guidance; detailed steps conflict with it. Write the goal, not the how.
- **Input schema includes credentials.** Never put username, password, or other secrets in the input schema. Use credentials instead. Deck auto-removes fields named `username`, `password`, etc.
- **Output schema mirrors one source's data model.** Design output for what your app needs, not what one website shows. Use generic field names so the same task works on every source.
- **Credentials stored in plaintext.** Always use the credential vault. Pass credentials through the API or use `create_credential_link` so secrets never touch your code.
- **Forgetting to handle `null` outputs.** Optional fields come back `null` if the source doesn't have them. Downstream tasks must tolerate `null` values.
- **Running tasks in parallel on the same credential.** By default, queueing is on—runs go one at a time. If you need parallel runs, disable queueing per credential, but be aware some sources treat simultaneous logins as suspicious.
- **Workflow references to missing fields.** If an upstream task doesn't populate a field, the reference resolves to `null`. Downstream tasks receive `null` for that field. Gate the step with an `if` condition if needed.
- **Session timeout.** Sessions close after 10 minutes with no task running. If you need to reuse a session, run the next task before the timeout.
- **Task status doesn't move forward.** Tasks start in `learning` status. They move to `test` after the first successful run, then to `live` after 3 more successes. Updating the task resets it to `learning`.
- **Credentials marked `invalid` after one failed run.** A credential becomes `invalid` only on `auth_invalid` errors. Other failures don't change its status. Update the credential with correct details to reset it to `unverified`.

## Verification checklist

Before submitting work with Deck:

- [ ] **Agent is scoped to a use case**, not a source (e.g., "Hotel Reservations", not "Hilton")
- [ ] **Task prompt describes the goal**, not step-by-step navigation
- [ ] **Input schema is source-agnostic** and doesn't include username/password fields
- [ ] **Output schema is generic** and works across all target sources
- [ ] **Credentials are stored in the vault**, not in code or logs
- [ ] **Sensitive fields are tokenized** if the task handles card numbers, SSNs, etc.
- [ ] **Workflow steps are ordered correctly** and later steps reference earlier outputs with `{{ }}` syntax
- [ ] **Workflow conditions are valid** (references point to earlier steps, syntax is correct)
- [ ] **Task runs are polled or subscribed to events** (don't assume immediate completion)
- [ ] **Interactions are handled** (MFA codes, security questions) or managed interactions are enabled
- [ ] **Error handling is in place** (check `errors` array on failed runs, handle `null` outputs)
- [ ] **Session reuse is within 10-minute timeout** if passing `session_id` between runs
- [ ] **Idempotency keys are set** on create/update/delete operations for safe retries

## Resources

**Comprehensive navigation:** https://docs.deck.co/llms.txt

**Critical pages:**
- [Quickstart](https://docs.deck.co/guides/quickstart) — Create an agent, task, source, and run your first task
- [Concepts](https://docs.deck.co/concepts/overview) — Agents, sources, credentials, tasks, workflows, triggers
- [Using the API](https://docs.deck.co/api/using-the-api) — Authentication, request format, response structure

---

> For additional documentation and navigation, see: https://docs.deck.co/llms.txt