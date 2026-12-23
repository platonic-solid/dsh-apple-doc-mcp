# Apple Doc MCP (`@local/dsh-apple-doc-mcp`)

Configuration-only DeepSeek Harness MCP bundle wrapping `apple-doc-mcp-server@1.9.6` (https://github.com/MightyDillah/apple-doc-mcp).

## Why it is pinned locally
- Runs directly with `node` against the vendored `node_modules/apple-doc-mcp-server/dist/index.js` — no `npx` network startup delay and no `~/.npm` cache permission issues.
- Stores its doc cache in `.cache/` inside this bundle directory.
- Works completely headless (no open Xcode project or per-agent folder approval required).

## Tools (`mcp__apple_docs__*`)
- `discover_technologies` — browse/filter Apple frameworks
- `choose_technology` — select active framework (required before searching)
- `current_technology` — show current active framework
- `search_symbols` — exact + wildcard symbol-first search with articles separated
- `get_documentation` — fetch detailed documentation for a symbol or path
- `get_version` — server version
