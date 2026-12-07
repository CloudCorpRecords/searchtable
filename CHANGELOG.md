# Changelog

## 0.1.0 (2026-12-06)

- First release: a forwarding client for the hosted com.entitysearchhq/site MCP server (v1.0.1). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `dataset_columns`, `dataset_search`, `dataset_row`, `dataset_compare`, `dataset_stats`, `dataset_top`, `dataset_provenance`, `enquiry_describe`, `enquiry_fields` — the full captured surface, 9 of 9 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `searchtable error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
