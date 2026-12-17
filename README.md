# Official Gitslice Plugins (`gitslice/plugins`)

First-party IDE and coding-agent plugin bundles for working with Gitslice slices, stacked changesets, ancestor guides, local hooks, and MCP servers.

- **Public slice:** [`gitslice/plugins`](https://gitslice.io/slices/gitslice/plugins) (`//gitslice/plugins`)

## Available Plugins

| Plugin | Path | What It Ships |
| --- | --- | --- |
| **Gitslice Agent Plugin** | [`gitslice/`](gitslice/) | Claude Code plugin manifest (`.claude-plugin/plugin.json`), canonical `SKILL.md`, local stdio MCP config (`.mcp.json` → `gs mcp`), and workspace lifecycle hooks (`hooks/hooks.json`) |

See [`gitslice/README.md`](gitslice/README.md) for complete setup instructions across Claude Code, Codex, Antigravity (AGY), OpenCode, and Pi.

## Quick Start

Check out only the plugins slice:

```bash
gs init gitslice/plugins ./gitslice-plugins
```

Install the `gs` CLI and load the plugin directly in Claude Code:

```bash
curl -fsSL https://gitslice.io/install.sh | sh
claude --plugin-dir ./gitslice-plugins/gitslice/plugins/gitslice
```

Or install the skill directly into any supported coding-agent harness via the CLI:

```bash
gs skill install --target claude   # or: codex, gemini, opencode, pi
gs workspace agent-setup --harness all
```

## Related Public Slices

- [`gitslice/cli`](https://gitslice.io/slices/gitslice/cli) — Standalone `gs` CLI & local runner daemon
- [`gitslice/gitslice`](https://gitslice.io/slices/gitslice/gitslice) — Full Go core repository
- [`gitslice/web`](https://gitslice.io/slices/gitslice/web) — Web app, docs, and hosted `SKILL.md` / `llms.txt`
