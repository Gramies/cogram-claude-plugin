# Distribution and submission

Claude Code's plugin marketplace is decentralized. There is no single central registry that ships with Claude Code that third parties submit to. Instead, every marketplace is a git repository with a `.claude-plugin/marketplace.json` file, and users add it by running `/plugin marketplace add owner/repo`.

That means "shipping" this plugin is just:

1. Push this repo to `github.com/Gramies/cogram-claude-plugin` (public).
2. Document the install snippet on thebreeth.com (already in the README).
3. Optionally, submit to community-maintained marketplace aggregators (see below).

## Anthropic's own marketplaces

Anthropic operates a small number of marketplaces under reserved names: `claude-code-marketplace`, `claude-plugins-official`, `anthropic-marketplace`, `anthropic-plugins`, `agent-skills`, `knowledge-work-plugins`, `life-sciences`. These names cannot be used by third parties (the marketplace name `breeth` is fine). As of the spec snapshot in `RESEARCH_NOTES.md`, there is no documented public submission process for getting added to those Anthropic-run marketplaces. If Anthropic opens one, watch:

- https://code.claude.com/docs/en/plugin-marketplaces
- https://github.com/anthropics/claude-plugins-official
- https://github.com/anthropics/claude-code

If a submission process appears, the typical flow for marketplace-of-marketplaces aggregators is to open a PR against the aggregator's `marketplace.json` that adds an entry for this plugin pointing at `github:Gramies/cogram-claude-plugin`.

## Community marketplace aggregators

A few community-run marketplaces aggregate third-party plugins. Submitting to them is optional and discoverability-only. As of writing, the most active are:

- https://github.com/cased/claude-code-plugins
- https://github.com/claude-code-plugin-marketplaces

To submit, fork the aggregator's repo, add an entry to its `.claude-plugin/marketplace.json` pointing at `Gramies/cogram-claude-plugin`, and open a PR. Check each aggregator's CONTRIBUTING file first.

## When ready to release

- [ ] Push to `github.com/Gramies/cogram-claude-plugin`.
- [ ] Tag a release: `git tag v0.1.0 && git push origin v0.1.0`.
- [ ] Set `"version": "0.1.0"` in `.claude-plugin/plugin.json` when you are happy locking it down (the manifest currently omits `version` so the commit SHA acts as the version; this is the recommended approach during early iteration).
- [ ] Update thebreeth.com install docs to reference the public repo.
- [ ] Smoke test from a clean machine: `/plugin marketplace add Gramies/cogram-claude-plugin` then `/plugin install breeth@breeth`, run `/mcp` and sign in to breeth, then ask Claude "which Breeth spaces am I in?".
- [ ] Optional: open PRs against community aggregators.
