# Research notes: Claude Code plugin spec

These notes summarize the Claude Code plugin and marketplace spec as documented at:

- https://code.claude.com/docs/en/plugins-reference (plugin manifest, components, env vars)
- https://code.claude.com/docs/en/plugin-marketplaces (marketplace.json, sources, distribution)
- https://code.claude.com/docs/en/slash-commands (note: this URL now redirects to the Skills doc; custom commands have been merged into Skills but `.claude/commands/*.md` still works)

Everything below is quoted or paraphrased from those pages. Anything uncertain is marked `TODO`.

## 1. Plugin manifest

- Filename: `.claude-plugin/plugin.json` at the plugin root.
- Only the `name` field is required (kebab-case, no spaces).
- Component directories (`commands/`, `agents/`, `skills/`, `hooks/`, etc.) live at the plugin root, NOT inside `.claude-plugin/`.
- All component paths in the manifest must be relative and start with `./`.
- Standard fields: `name`, `version`, `description`, `author` (object with `name`, `email`, `url`), `homepage`, `repository`, `license`, `keywords`, `skills`, `commands`, `agents`, `hooks`, `mcpServers`, `outputStyles`, `lspServers`, `userConfig`, `dependencies`.

## 2. MCP server declaration

Two options:

- Inline under `mcpServers` in `plugin.json`.
- Separate file: default `.mcp.json` at plugin root, or custom path via the `mcpServers` field in `plugin.json`.

Format is standard MCP server config:

```json
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["..."],
      "env": { "KEY": "value" }
    }
  }
}
```

Plugin MCP servers start automatically when the plugin is enabled.

## 3. Slash commands

- Default location: `commands/` directory at the plugin root.
- Each `.md` file becomes a `/<filename>` command. The plugin namespaces it: a command named `breeth-login.md` in a plugin named `breeth` becomes `/breeth:breeth-login` (TODO: verify exact namespace form — the skills doc says `plugin-name:skill-name`; for commands it appears the same convention is used).
- Files support YAML frontmatter:
  - `description`: shown in autocomplete
  - `argument-hint`: hint text for expected arguments
  - `allowed-tools`: space-separated tool list pre-approved while the command runs
  - `disable-model-invocation: true`: prevents Claude from auto-invoking the command, only the user can fire it (recommended for actions with side effects, like login)
  - `model`, `effort`, `context`, `agent`: optional behavior controls
- Body is a prompt template. `$ARGUMENTS`, `$N`, `$ARGUMENTS[N]` are substituted from user input.
- `` !`command` `` syntax in the body runs the shell command before the prompt is sent and inlines the output.

## 4. Environment variable injection

Two flavors:

- Bundled path vars: `${CLAUDE_PLUGIN_ROOT}`, `${CLAUDE_PLUGIN_DATA}`, `${CLAUDE_PROJECT_DIR}` are substituted inline in MCP configs, hook commands, skill content, agent content, and monitor commands.
- User-supplied values via `userConfig`: each declared option is referenced as `${user_config.<key>}` in MCP and LSP configs, hook commands, and monitor commands. Non-sensitive values can also be substituted in skill and agent content. All values are also exported to plugin subprocesses as `CLAUDE_PLUGIN_OPTION_<KEY>`.

`userConfig` options support a `sensitive: true` flag. Sensitive values are stored in the system keychain (or `~/.claude/.credentials.json` where the keychain is unavailable) rather than in `settings.json`. The user is prompted for `userConfig` values when the plugin is enabled.

This is the spec-blessed way to handle API keys: declare `api_key` in `userConfig` with `sensitive: true`, and reference it as `${user_config.api_key}` in the MCP server args.

## 5. Marketplace

- File: `.claude-plugin/marketplace.json` at the marketplace repo root.
- Required top-level fields: `name` (kebab-case), `owner` (object with `name`, optional `email`), `plugins` (array).
- Each plugin entry needs at least `name` and `source`. `source` can be a relative path (must start with `./`) or an object for `github`, `url`, `git-subdir`, or `npm` sources.
- For a single-plugin repo where the marketplace and the plugin are the same repo, the plugin source is `"./"`.
- Reserved marketplace names that third parties cannot use: `claude-code-marketplace`, `claude-code-plugins`, `claude-plugins-official`, `anthropic-marketplace`, `anthropic-plugins`, `agent-skills`, `knowledge-work-plugins`, `life-sciences`, plus impersonating variants.

User-side install flow:

```
/plugin marketplace add <github-owner>/<repo>
/plugin install <plugin-name>@<marketplace-name>
```

Or pin to a ref:

```
/plugin marketplace add owner/repo@v1.0.0
```

## 6. Reserved field gotcha for our plugin

- `version` in `plugin.json` pins the version. Pushing new commits without bumping it does nothing for existing users. We're omitting `version` from `plugin.json` so the git commit SHA acts as the version during early iteration. Once stable, bump to `1.0.0` and follow semver. (Spec: "If you're iterating quickly, leave `version` unset so the git commit SHA is used instead.")
- We set `version` only in the marketplace entry as documentation. The spec says `plugin.json` wins if both are set; with `plugin.json` omitting it, the marketplace entry value applies.

## 7. Open questions / TODOs (flagged for the user)

- The `mcp-remote` shim (`npm:mcp-remote`) is what users currently run for Claude Desktop. Confirmed it works for streamable HTTP MCP servers. We assume it works the same way under Claude Code's plugin MCP loader. If Claude Code grows native remote-MCP support (so we can drop the `npx mcp-remote` shim and just point at the URL directly), switch to that.
- Plugin slash command namespacing: the skills doc documents `plugin-name:skill-name`. The commands reference does not explicitly state the form. We are assuming the user will type `/breeth-login` (since the plugin namespace is "breeth") and Claude Code resolves to `breeth:breeth-login`. If users have to type the fully qualified form, the README needs updating.
- There is no public "central marketplace submission" process documented in the marketplace spec. Anthropic operates its own marketplaces (`anthropic-marketplace`, `claude-plugins-official`) and reserves those names. Third parties distribute by sharing their own GitHub repo URL. See `SUBMISSION.md`.

## Resolved 5 Dec 2026

- Claude Code supports remote servers natively: the plugin now declares `{"type": "http", "url": "https://mcp.thebreeth.com/mcp"}` and signs in with OAuth through `/mcp`. `userConfig.api_key` and the `npx mcp-remote` shim are gone.
- Plugin commands are namespaced: `/breeth:breeth-login`, `/breeth:breeth-help` (per https://code.claude.com/docs/en/plugins/components.md).
