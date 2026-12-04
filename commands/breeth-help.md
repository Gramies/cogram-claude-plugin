---
description: Show getting-started help for the Breeth Claude Code plugin.
disable-model-invocation: true
---

# Breeth for Claude Code

Breeth is shared memory for your team's AI. Everyone has a private My Space; team spaces hold what the team has agreed, each decision kept with the reason behind it.

## Get started

1. Run `/breeth:breeth-login` and follow the steps to sign in with your Breeth account.
2. Ask: "What did we decide about staging deploys, and why?"

## What Claude can do

| Tool | When Claude uses it |
|---|---|
| `recall` | You ask what was decided, or about a person, project or topic. Searches My Space and every team space you can read |
| `my_spaces` | You ask which spaces you're in, or a space name is unclear |
| `drafts` | You ask what's waiting for your review |
| `save` | "Remember that…". Goes to your private My Space |
| `propose` | Something the team should know or follow. Becomes a draft, with its why, for a Lead to approve |
| `decide` | You approve or reject a draft (if you're allowed to in that space) |
| `forget` | "Forget that". Removes a note or fact you saved |

Two Breeth commands also show up in Claude Code's `/` menu:

- **breeth-capture**: paste meeting notes or a chat and Claude proposes each decision to the right team space.
- **breeth-catch-up**: what changed in your spaces and what waits for you.

## Commands from this plugin

- `/breeth:breeth-login`: sign in, sign out or switch account.
- `/breeth:breeth-help`: this help.

## Troubleshooting

- Breeth tools don't appear: run `/mcp` and check **breeth** is connected. If it asks you to sign in, do that.
- "unauthorized": your sign-in was removed or expired. Run `/mcp`, pick **breeth**, sign in again.
- "spaces_off": team spaces aren't switched on for your workspace yet. `save` and `recall` still work.
- Anything else: run `claude --debug` and look for `breeth`, or write to support@thebreeth.com.

## Links

- Product: https://thebreeth.com
- Docs: https://docs.thebreeth.com/docs/mcp/tools
- Plugin source: https://github.com/Gramies/cogram-claude-plugin
