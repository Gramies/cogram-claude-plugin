---
description: Configure your Breeth API key for this Claude Code session.
disable-model-invocation: true
---

The Breeth plugin reads your API key from a plugin user-config value named `api_key`. The key is stored in the system keychain (or `~/.claude/.credentials.json` on systems without a keychain), so it is not written to your `settings.json` and is not synced to git.

There are two ways to set or update the key.

## Option 1: re-run the plugin's configuration prompt (recommended)

Run:

```
/plugin
```

Open the Breeth plugin from the list, then choose "Configure" (or the equivalent option in your Claude Code version). Paste the API key when prompted. Claude Code will store the value in the keychain and the MCP server will pick it up on the next session.

If your build of Claude Code does not show a "Configure" option, disable then re-enable the plugin from the `/plugin` menu. The user-config prompt fires on enable.

## Option 2: set the environment variable manually

If you prefer to manage the key yourself, export it before starting Claude Code:

```bash
export CLAUDE_PLUGIN_OPTION_API_KEY="ck_live_..."
claude
```

Claude Code exports every `userConfig` value into the plugin subprocess as `CLAUDE_PLUGIN_OPTION_<KEY>`, so the MCP server sees the value. Note: this overrides the keychain value only for the current shell.

## Verify it worked

After setting the key, in a new Claude Code session ask:

> What MCP tools do you have from Breeth?

Claude should list the tools exposed by `mcp.thebreeth.com`. If it does not, run `claude --debug` and look for `breeth` in the MCP server startup logs.

## Get an API key

If you do not have one yet, sign up at https://thebreeth.com and copy the key from your dashboard. Keys start with `ck_live_`.
