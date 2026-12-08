# Deck Agents for Claude

Deck (https://deck.co) runs browser agents that sign in to websites without public APIs, such as utility, vendor, telecom and billing portals. They complete a task and return structured JSON plus the original files. This plugin lets Claude manage and run those agents from a conversation. Use it to connect a portal, fetch bills and invoices, build reusable tasks, workflows and schedules, and find out why a run failed.

## What's included

### Skill

**deck**: Deck's official agent skill (from https://docs.deck.co/skill.md). It covers building agents and tasks, collecting credentials, running tasks against sites without APIs, chaining workflows, scheduling triggers, and handling MFA and verification prompts. It triggers on requests like "Create a Deck agent that fetches my latest bill", "Run this task on all my credentials" or "Set up a workflow that rebooks when the price drops".

### MCP servers

| Server | URL | Purpose | Auth |
|---|---|---|---|
| `deck` | `https://mcp.deck.co/mcp` | Manage agents, sources, credentials, tasks, runs, workflows and triggers in your Deck organization | OAuth sign-in with your Deck account (scopes `deck:read`, `deck:write`, `user:org:read`) |
| `deck-docs` | `https://docs.deck.co/mcp` | Search Deck's public documentation | None |

## Setup

1. Install the plugin from the Claude directory, or in Claude Code:
   ```
   /plugin install deck-co --marketplace buildwithdeck/deck-plugins
   ```
2. When Claude first uses the `deck` server, sign in with your Deck account in the browser window that opens. No API keys or environment variables are needed.
3. Don't have an account? Sign up at https://deck.co. The `deck-docs` server works without one.

## How your data is handled

- **Credentials never pass through Claude.** Logins are collected through a secure Deck credential link and stored in Deck's Credential Vault. The plugin tells Claude never to ask for passwords or MFA codes in chat.
- The plugin sends requests only to the two Deck servers above. It runs no local code, hooks or scripts and collects no telemetry.
- Run results (for example bill amounts, due dates and captured documents) come back from your Deck organization into the conversation.

## Usage tips

- Describe goals, not clicks: "fetch the latest bill" works better than step-by-step instructions.
- New tasks start in `learning` and become `live` after successful runs. Editing a task resets it.
- For production, send results to a webhook rather than having Claude check on runs.

## Support

- Documentation: https://docs.deck.co
- Website: https://deck.co
- Privacy: https://deck.co/privacy-policy

## License

MIT. See [LICENSE](LICENSE).
