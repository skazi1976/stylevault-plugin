# StyleVault: human hair wig finder for AI assistants (remote MCP server)

Find human hair wigs on AliExpress from Claude, ChatGPT, Cursor, VS Code, Cline or any MCP client, with starting prices for the shopper's delivery country, and read StyleVault's wig guides in English, German, French, Spanish, Portuguese and Dutch, including choosing a wig during chemotherapy, wigs for alopecia and who pays for a wig in 13 countries.

- **Endpoint:** `https://stylevaultdeals.com/mcp` (Streamable HTTP)
- **No install, no account, no API key:** a hosted, read-only server
- **Official MCP Registry:** `com.stylevaultdeals/wigs`
- **Docs:** https://stylevaultdeals.com/mcp · **Website:** https://stylevaultdeals.com

## Connect

Most clients accept this config:

```json
{
  "mcpServers": {
    "stylevault": {
      "type": "http",
      "url": "https://stylevaultdeals.com/mcp"
    }
  }
}
```

| Client | How |
|---|---|
| Claude (web / desktop) | Settings → Connectors → Add custom connector → URL `https://stylevaultdeals.com/mcp` |
| Claude Code | `claude mcp add --transport http stylevault https://stylevaultdeals.com/mcp` |
| Cursor | Install this plugin, or add the JSON above to `~/.cursor/mcp.json` |
| VS Code | Command Palette → *MCP: Add Server* → HTTP → `https://stylevaultdeals.com/mcp` |
| Cline / Kilo / Windsurf | Add a remote server with type `streamableHttp` and the URL above |
| Clients without HTTP support | `npx -y mcp-remote https://stylevaultdeals.com/mcp` |

See [llms-install.md](llms-install.md) for step-by-step instructions an AI agent can follow.

## Tools

All three tools are read-only.

### `search_wigs`
Human hair wigs, toppers, closures and men's hair systems. Human hair listings come first; synthetic wigs are left out unless the query asks for them.

| Parameter | Type | Notes |
|---|---|---|
| `query` | string, **required** | The wig in seller terms: texture, length in inches, lace (13x4, 13x6, 5x5, glueless), colour code (1B, 613, 99J), density. English, Spanish, Portuguese and French are understood |
| `country` | string | ISO 3166-1 alpha-2 delivery country (`US`, `GB`, `DE`, `FR`, `NG`…). Default `US` |
| `max_results` | integer | 1–12, default 6 |

Returns listings with the starting price in the delivery country's currency (the shortest length and smallest lace option), order count, positive feedback, image and link, the date the prices were read, and a link to all results on stylevaultdeals.com.

### `search_guides`
Searches about 60 guides in six languages: reading an AliExpress wig listing, lace types, density, cap size, length by height, delivered price with VAT and duty, prices by style and length, wigs during chemotherapy, wigs for alopecia, and whether insurance or the health service pays for a wig in the US, UK, Germany, Austria, Switzerland, France, Belgium, the Netherlands, Spain, Mexico and Brazil.

| Parameter | Type | Notes |
|---|---|---|
| `query` | string, **required** | Topic in any of the six languages |
| `language` | string | `en`, `de`, `fr`, `es`, `pt` or `nl`. Default: any, English first |
| `max_results` | integer | 1–10, default 5 |

### `get_guide`
Returns one guide as Markdown (headings, tables, FAQ, sources), by a URL from `search_guides`.

## Prompts

- `find_wig`: describe the wig you want and get the best few listings for your country
- `wig_for_hair_loss`: practical help choosing a wig for chemotherapy or alopecia, and whether insurance or the health service pays, for your country

## Notes

- Prices are starting prices read from AliExpress on the date returned and change often.
- Listing links are affiliate links: StyleVault may earn a commission at no extra cost to the buyer. Results are ordinary search results, not paid placements.
- The hair loss guides are general information, not medical advice; every page lists its official sources.
- Privacy: https://stylevaultdeals.com/privacy · Contact: hello@stylevaultdeals.com

## License

MIT
