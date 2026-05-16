---
description: Show getting-started help for the Breeth Claude Code plugin.
disable-model-invocation: true
---

# Breeth for Claude Code

Breeth is a memory layer that lets Claude store and recall context across sessions. This plugin wires the hosted Breeth MCP server into your Claude Code session.

## What you can do

Once the plugin is installed and your API key is configured, Claude can:

- Write episodes (decisions, preferences, facts) to your Breeth project so they persist across sessions.
- Retrieve relevant memories on demand by querying Breeth with a natural-language prompt.
- Surface profile and knot information that Breeth derives from your prior episodes.

The exact tool list is exposed by the MCP server at `https://mcp.thebreeth.com/mcp`. Ask Claude "what Breeth tools do you have?" to see the live list.

## Quick start

1. Sign up at https://thebreeth.com and grab your API key (starts with `ck_live_`).
2. Run `/breeth-login` in Claude Code and follow the prompts.
3. Try a query: "Recall what you know about my hiring preferences from Breeth."

## Useful commands

- `/breeth-login` — configure or rotate your Breeth API key.
- `/breeth-help` — show this help.
- `/plugin` — open the Claude Code plugin manager (enable, disable, configure, update).

## Troubleshooting

- Plugin tools do not appear: run `claude --debug` and look for `breeth` in the startup logs. The most common cause is a missing or invalid API key.
- 401 Unauthorized: the key has been revoked or copied incorrectly. Rotate it from your Breeth dashboard and run `/breeth-login` again.
- `npx mcp-remote` not found: install Node.js 18 or later. The plugin shells out to `npx` to run the remote-MCP shim.

## Links

- Product: https://thebreeth.com
- Docs: https://docs.thebreeth.com
- Plugin source: https://github.com/Gramies/cogram-claude-plugin
