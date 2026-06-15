# mcp-registry

Public MCP server registry exposing the **claude-mem (`mcp-search`)** server, in
[MCP registry v0.1](https://modelcontextprotocol.io) format, so it can be allowlisted by
GitHub Copilot CLI / VS Code enterprise "Registry only" MCP policies.

This repo exists because the original registry URL (`oneplace.dev.embraer.com.br/mcp.json`)
sits behind a Cloudflare WAF that 403s non-browser fetches — Copilot never receives JSON.
GitHub Pages here is publicly fetchable and not WAF-gated.

## URLs

After GitHub Pages is enabled (Settings → Pages → branch `main` / root):

- Registry base (configure this in the Copilot policy — Copilot appends `/v0.1/servers`):
  `https://gutierrezhenrique.github.io/mcp-registry`
- Servers list (appended path): `https://gutierrezhenrique.github.io/mcp-registry/v0.1/servers`
- Flat file (some consumers fetch directly): `https://gutierrezhenrique.github.io/mcp-registry/mcp.json`
- Raw (always available, no Pages needed):
  `https://raw.githubusercontent.com/GutierrezHenrique/mcp-registry/main/mcp.json`

## Server

| Field | Value |
|-------|-------|
| Server ID | `mcp-search` (must match the installed server ID exactly) |
| Package | `claude-mem` (npm) |
| Transport | stdio |
