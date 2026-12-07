# Deck plugins

Plugins that bring [Deck](https://deck.co) into AI assistants. Deck runs browser agents that sign in to websites without public APIs, such as utility, vendor and billing portals. The agents complete tasks and return structured data plus the original files.

## Plugins

| Plugin | What it does |
|---|---|
| [`deck-co`](plugins/deck-co) | Connect portals, fetch bills and invoices, build tasks and workflows, and troubleshoot runs from Claude, using Deck's hosted MCP server |

## Install in Claude Code

```
/plugin marketplace add buildwithdeck/deck-plugins
/plugin install deck-co@deck-plugins
```

Then sign in with your Deck account when prompted.

## Docs

- Deck documentation: https://docs.deck.co
- Privacy: https://deck.co/end-user-privacy-policy

## License

MIT
