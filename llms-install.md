# Installing the StyleVault MCP server (instructions for AI agents)

StyleVault is a **hosted, remote MCP server**. There is nothing to download, build or run locally, and no API key, account or environment variable is needed.

- Transport: Streamable HTTP
- URL: `https://stylevaultdeals.com/mcp`
- Auth: none
- Tools: `search_wigs`, `search_guides`, `get_guide` (all read-only)

## Steps

1. Open the user's MCP settings file for the current client (for Cline: `cline_mcp_settings.json`).
2. Add this entry inside `mcpServers` (keep any existing servers):

```json
"stylevault": {
  "type": "streamableHttp",
  "url": "https://stylevaultdeals.com/mcp",
  "disabled": false,
  "autoApprove": []
}
```

   Some clients use `"type": "http"` instead of `"streamableHttp"`: use whichever the client documents for remote HTTP servers.

3. Save the file. The client connects automatically; no local process needs restarting.
4. If the client cannot connect to remote HTTP servers, use the stdio bridge instead (requires Node.js 18+):

```json
"stylevault": {
  "command": "npx",
  "args": ["-y", "mcp-remote", "https://stylevaultdeals.com/mcp"]
}
```

## Verify

Call `search_wigs` with:

```json
{ "query": "body wave lace front wig 24 inch", "country": "US", "max_results": 3 }
```

A working install returns three listings with a price in USD and a link each, plus an "All results" link to stylevaultdeals.com.
