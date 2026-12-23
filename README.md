# dsh-apple-doc-mcp

DeepSeek Harness MCP bundle for **headless** Apple Developer Documentation search, wrapping [`apple-doc-mcp-server@1.9.6`](https://github.com/MightyDillah/apple-doc-mcp).

No Xcode window, project, or approval prompt required.

## Tools (`mcp__apple_docs__*`)

| Tool | Purpose |
|---|---|
| `discover_technologies` | Find a framework identifier (e.g. Core ML, Metal, Vision, Foundation Models) |
| `choose_technology` | Select the active framework (required before `search_symbols`) |
| `current_technology` | Show current selection |
| `search_symbols` | Exact + wildcard (`*`/`?`) symbol-first search; articles returned separately |
| `get_documentation` | Full docs for a symbol or path |
| `get_version` | Server version |

## Install

```sh
npm install
```

Then install the local directory as a DSH bundle (e.g. via Plugins → Add plugin, or `dsh plugin --profile desktop add <this-dir>`). In `cordis.patch.yml`, replace the absolute `/Users/...` paths with your own checkout path.

Doc cache lives in `.cache/` inside this directory.
