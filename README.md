# Breeth for Claude Code

The official [Breeth](https://thebreeth.com) plugin for Claude Code. Breeth is shared memory for your team's AI: a private My Space for each person, and team spaces that hold what the team has agreed, each decision with the reason behind it.

## Install

In Claude Code (CLI or VS Code extension), run:

```
/plugin marketplace add Gramies/cogram-claude-plugin
/plugin install breeth@breeth
```

Then sign in:

1. Run `/mcp`.
2. Pick **breeth** and choose to sign in.
3. Approve the connection in the Breeth page that opens in your browser.

There is no API key to paste. Claude Code keeps the sign-in and refreshes it on its own.

No account yet? Sign up at https://thebreeth.com.

## What Claude can do

| Tool | What it does |
|---|---|
| `recall` | Search your My Space and every team space you can read |
| `my_spaces` | Your spaces and what you can do in each |
| `drafts` | Drafts waiting for your review |
| `save` | Save a note to your private My Space |
| `propose` | Propose a decision, rule or commitment to a team space, with its why |
| `decide` | Approve or reject a draft, if you're allowed to in that space |
| `forget` | Forget a note or fact you saved |

The server also offers two commands, **breeth-capture** (turn notes into proposals) and **breeth-catch-up** (what changed in your spaces). Every field is in the [tool reference](https://docs.thebreeth.com/docs/mcp/tools).

## Commands

- `/breeth:breeth-login`: sign in, sign out or switch account.
- `/breeth:breeth-help`: getting-started overview.

## How it works

The plugin declares one remote MCP server in `.claude-plugin/plugin.json`:

```json
{
  "mcpServers": {
    "breeth": {
      "type": "http",
      "url": "https://mcp.thebreeth.com/mcp"
    }
  }
}
```

Claude Code connects to it directly over streamable HTTP and signs in with OAuth. Nothing runs on your machine, and the plugin needs no Node.js.

Claude acts as you, with your access in each space. Team spaces change only through review: Claude proposes, and a Lead, Manager or Admin of the space approves. Nobody, Admins included, can read another person's My Space.

## Requirements

Claude Code recent enough to support plugins and remote HTTP MCP servers. See the [plugins reference](https://code.claude.com/docs/en/plugins-reference).

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Breeth tools don't appear | Not signed in | Run `/mcp`, pick **breeth**, sign in |
| `unauthorized` | Sign-in removed or expired | Run `/mcp` and sign in again |
| `spaces_off` | Team spaces not switched on for your workspace | `save` and `recall` still work; ask your Admin |

Run `claude --debug` to see MCP connection output.

## Privacy and data handling

The MCP server runs on Breeth's infrastructure at `https://mcp.thebreeth.com/mcp`. Tool calls count toward your Breeth workspace's usage. See the [privacy policy](https://thebreeth.com/legal/privacy).

## Uninstall

```
/plugin uninstall breeth@breeth
/plugin marketplace remove breeth
```

To revoke the connection on Breeth's side too, open https://www.thebreeth.com/app, go to **Connect your AI**, and choose **Disconnect** next to Claude Code.

## License

MIT. See [LICENSE](LICENSE).
