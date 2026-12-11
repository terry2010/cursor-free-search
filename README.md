# free-search for Cursor

[![npm](https://img.shields.io/npm/v/@free-search/mcp?label=mcp%20server)](https://www.npmjs.com/package/@free-search/mcp)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![engines](https://img.shields.io/badge/keyless%20engines-25-blue)](https://github.com/terry2010/free-search-core)
[![llms.txt](https://img.shields.io/badge/llms.txt-agent--readable-purple)](llms.txt)


**Zero-config web search for Cursor.** 25 keyless engines with failure-aware fallback, cross-engine consensus verification, page fetching, and live engine health probes. No API key. No account. Works with any model. *(Unofficial community plugin, not affiliated with Anysphere.)*

## Install

From the Cursor Marketplace (submission pending review), or add the MCP server directly in Cursor's `mcp.json`:

```json
{
  "mcpServers": {
    "free-search": { "command": "npx", "args": ["-y", "@free-search/mcp"] }
  }
}
```

Requires Node.js — the MCP server runs via `npx -y @free-search/mcp` (canonical shell).

## What you get

| Tool | What it does |
|---|---|
| `free_search` | Web search across 25 keyless engines. Default: failure-aware fallback chain. Pin one with `engine`, or `engine: "all"` for **parallel fan-out with consensus-ranked results** — URLs confirmed by multiple independent engines rank higher. |
| `free_fetch` | Fetch any URL → clean markdown of the main content. |
| `free_search_test` | Live probe: per-engine latency, result counts, failure classes (quota/bot-wall/region). |

Plus a bundled **consensus-search skill** teaching the agent when multi-engine verification matters — and when it doesn't (breaking news favors single-engine freshness).

## Why use this when Cursor has a built-in Web tool?

- **Consensus** — Cursor's Web tool is one pipeline. It can't answer "how many independent engines agree on this?" — the strongest cheap trust signal for API signatures, version facts, security-sensitive answers.
- **Failure transparency** — `free_search_test` shows which engines are rate-limited/bot-walled/healthy right now.
- **Zero keys forever** — no account, no quota, no vendor relationship.

## Honest limitations

Consensus favors established pages; index freshness is inherited (all search engines lag reality); keyless engines get soft-banned routinely — the fallback chain routes around it, but paid dedicated indexes win on hard queries.

Part of the [free-search family](https://github.com/terry2010/free-search). MIT licensed.
