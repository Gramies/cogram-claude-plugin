# Breeth for Claude Code

The official [Breeth](https://thebreeth.com) plugin for Claude Code. Adds a hosted memory layer to your Claude Code session via an MCP server, so Claude can store and recall context across sessions.

## Install

In Claude Code (CLI or VS Code extension), run:

```
/plugin marketplace add Gramies/cogram-claude-plugin
/plugin install breeth@breeth
```

On install, Claude Code prompts you for your Breeth API key. Paste a key that starts with `ck_live_`. The key is stored in your system keychain, never in `settings.json`, and never synced to git.

That is the entire install. The Breeth MCP server starts automatically when the plugin is enabled.

## Get a Breeth API key

1. Sign up at https://thebreeth.com.
2. Open the dashboard, go to Settings, then API keys.
3. Create a key. It starts with `ck_live_`. Copy it.
4. Paste it into the prompt that fires when the plugin is enabled, or run `/breeth-login` to set it later.

## Commands

- `/breeth-login` — set or rotate your Breeth API key.
- `/breeth-help` — getting-started overview.

You can also ask Claude things like "what Breeth tools do you have?" to see the live tool list exposed by the MCP server.

## How it works

The plugin declares a single MCP server in `.claude-plugin/plugin.json`:

```json
{
  "mcpServers": {
    "breeth": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.thebreeth.com/mcp",
        "--header",
        "Authorization: Bearer ${user_config.api_key}"
      ]
    }
  }
}
```

`mcp-remote` is the standard shim for connecting a stdio-based MCP client to a remote streamable HTTP MCP server. Your API key is interpolated in via Claude Code's `userConfig` substitution, so it never lands in plain text on disk.

## Requirements

- Claude Code (CLI or VS Code extension), recent enough to support plugins. The plugin manifest format requires the `.claude-plugin/` layout and `userConfig` substitution, which are documented in the current [Plugins reference](https://code.claude.com/docs/en/plugins-reference).
- Node.js 18 or later, available on your PATH as `npx`. The plugin uses `npx` to run `mcp-remote`.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Breeth tools do not appear | Plugin not enabled or API key missing | Run `/plugin`, verify Breeth is enabled, then `/breeth-login` |
| 401 from `mcp.thebreeth.com` | Key revoked or mistyped | Rotate key in dashboard, run `/breeth-login` |
| `command not found: npx` | Node.js not installed | Install Node 18+ from nodejs.org or your package manager |
| Plugin loads but server crashes | `mcp-remote` fetch failed | Run `claude --debug` and check the MCP startup section |

Run `claude --debug` to see plugin loading and MCP server startup output.

## Privacy and data handling

The MCP server runs on Breeth's infrastructure at `https://mcp.thebreeth.com/mcp`. Every tool call sent through this plugin is metered against your Breeth account. Your API key is sent only to that endpoint and is stored locally in your OS keychain.

## Uninstall

```
/plugin uninstall breeth@breeth
/plugin marketplace remove breeth
```

The keychain entry for your API key is deleted automatically when the plugin is uninstalled from its last scope. Use `--keep-data` on uninstall if you want to keep it.

## License

MIT. See [LICENSE](LICENSE).

## TODOs and uncertain spec items

These are points where the public Claude Code plugin spec leaves room for interpretation. See [RESEARCH_NOTES.md](RESEARCH_NOTES.md) for the full audit.

- The plugin assumes the `npx mcp-remote` shim is the right way to connect to a streamable HTTP MCP server from a plugin. If Claude Code ships native remote-MCP support (e.g. a `"type": "http"` field), we should switch to that and drop the Node dependency.
- Slash commands ship under the plugin's namespace. The skills doc documents `plugin-name:skill-name`; for commands the exact resolved form should be `/breeth:breeth-login`, but Claude Code typically lets you type the unqualified form as long as there are no collisions. If you see the unqualified form fail, use the namespaced form.
