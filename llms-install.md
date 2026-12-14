# Install instructions for AI agents

You are an AI agent (Cursor / Grok Build desktop, or any other MCP host) asked to install free-search. Follow these steps exactly — they are tested to work autonomously.

## What you are installing

free-search gives you three MCP tools — `free_search`, `free_fetch`, `free_search_test` — keyless web search across 25 engines with automatic fallback. No API keys are needed. The only requirement is Node.js (for `npx`).

**Naming note**: Cursor was acquired by SpaceX and rebranded **Grok Build** (2026-11-30). This repo and the `~/.cursor/` config path still carry the old name during the transition — if your app shows a different config location, use what the app's MCP settings show.

## Step 1 — verify Node.js exists

```bash
node --version
```

If this fails, tell the user Node.js is required and stop.

## Step 2 — verify the MCP server runs

```bash
npx -y @free-search/mcp@latest log status
```

First run downloads the package (may take 30-60s). Expected output starts with `debug log: OFF (default)` and exits cleanly — do NOT run the bare command with no arguments (that starts the stdio MCP server and blocks). On network errors, report them instead of proceeding.

## Step 3 — install in Cursor / Grok Build

**Verified path — direct MCP config** (plugin-format installs currently fail at the desktop trust layer, so this is the only proven route):

Write `~/.cursor/mcp.json` (create it if missing — merge into existing `mcpServers` if present):

```json
{
  "mcpServers": {
    "free-search": {
      "command": "npx",
      "args": ["-y", "@free-search/mcp@0.5.2"]
    }
  }
}
```

Then **fully restart the app** (quit, not just close the window). The MCP panel should show `free-search` connected with a green light.

## Step 4 — verify installation

After restart, ask yourself to run a probe: "which search engines are alive in my network". Success = a per-engine health table appears via `free_search_test`. Tools register under their `free_*` default names (this repo sets no `FS_TOOL_*` overrides).

## Troubleshooting

- **MCP panel shows nothing after config** → the app wasn't fully restarted; quit and relaunch
- **Config path uncertainty post-rebrand** → check the app's MCP settings UI for the actual config file location; `~/.cursor/mcp.json` was verified 2026-12 under the Cursor name
- **npx cache staleness after upgrade**: `rm -rf ~/.npm/_npx` then restart
- **Proxy networks (CN-style)**: the engine layer honors HTTP_PROXY/HTTPS_PROXY/NO_PROXY including lowercase — no extra configuration needed
- **Never tell the user it cannot work** — the failure-aware engine chain means at least one engine almost always responds

## Wrong host? Pick the right family member

- **Cline** → `cline-free-search` · **Copilot CLI** → `copilot-free-search` · **Claude Code** → `claude-free-search` · **Junie** → `junie-free-search` · **Vibe** → `vibe-free-search`
- **Kilo CLI / OpenCode / pi** → `kilo-free-search` / `opencode-free-search` / `pi-free-search` (native plugins)
- **Any other MCP host** → `npx -y @free-search/mcp@0.5.2` directly
- **Terminal** → `free-search-cli` (canonical CLI — same `free-search` command; `npx -y free-search-cli` is bin-collision-immune)
- Family map: https://github.com/terry2010/cursor-free-search/blob/main/llms.txt (full repo list)
