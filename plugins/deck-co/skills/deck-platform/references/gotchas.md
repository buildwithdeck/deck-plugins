# Deck gotchas and verification checklist

## Gotchas

- Credentials are write-only: the API never returns them. Do not promise to "show" a stored login.
- Any change to a task resets its maturity to `learning`.
- Login fields are stripped from task input schemas; do not add username/password inputs.
- Browser sessions close after 10 idle minutes.
- Credential persistence (saved login state) is best effort. Enable it only when the source honors saved login, and still handle MFA.
- Each interaction type (MFA, security question) is prompted at most twice per run.
- A workflow's first-step input is the same for every credential it runs on.
- Missed trigger fires are not backfilled.
- Idempotency keys expire after 24 hours.
- Rate limits are shared across the whole organization: retry HTTP 429 with exponential backoff.
- Handle errors by their `type` and `code`, never by parsing the `message` text.
- Responses use cursor pagination: follow the cursor until it is empty when listing runs, credentials or documents.

## Verification checklist (before calling a build "done")

- [ ] Agent is scoped to a use case, not a single source
- [ ] Task prompt states a goal, with inputs referenced by name
- [ ] Input schema contains only fields that change per run
- [ ] Output schema is source-generic; optional fields allowed to be `null`
- [ ] Credentials stored (via credential link) and `verified` before runs
- [ ] Sensitive output fields tokenized or masked
- [ ] Task reached at least `test` maturity
- [ ] `interaction_required`, `failed` and `canceled` outcomes are handled
- [ ] Event destination (webhook/queue) configured for production use
- [ ] Trigger concurrency fits within session limits
- [ ] Workflow step references validated
