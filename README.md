# Class Action Hero MCP Server

A Model Context Protocol (MCP) server for the Class Action Hero open dataset of U.S. class action settlements. It gives AI assistants and MCP clients live access to every open settlement we track: claim deadlines, fund sizes, proof requirements, official claim links, and, for closed cases, whether the money has actually been paid out.

The server is hosted. There is nothing to install and no API key is needed for the free tools.

**Endpoint:** https://mcp.classactionhero.app/ (Streamable HTTP, JSON-RPC 2.0, MCP protocol 2025-03-26)

## Connect

Add the remote server to any MCP client that supports streamable HTTP:

```json
{
  "mcpServers": {
    "class-action-hero": {
      "url": "https://mcp.classactionhero.app/"
    }
  }
}
```

Claude Code:

```bash
claude mcp add --transport http class-action-hero https://mcp.classactionhero.app/
```

Health check: `GET https://mcp.classactionhero.app/health`

## Tools

| Tool | What it does |
|---|---|
| `search_settlements` | Search open U.S. class action settlements by keyword (matches name, eligibility text, and administrator). Returns matching settlements with deadlines, funds, and official claim links. |
| `get_settlement` | Get one settlement by its Class Action Hero slug (the id used in classactionhero.app/s/<slug>/ URLs). Searches open settlements first, then the closed archive; closed results include payment stage when known. |
| `list_closing_soon` | List open settlements whose claim deadline falls within the next N days (Pacific time), soonest first. Only settlements with a dated deadline are included. |
| `list_closed_settlements` | List closed settlements from the archive, optionally filtered by keyword. Each result includes the payment stage from Payment Watch when the case is tracked there. |
| `get_payout_status` | Get the payment status of one closed settlement by slug: current stage, announced payment date if any, and when it was last checked. |

All five tools are free. The data updates daily.

## The dataset

- 337 open settlements, $5.90B in published settlement funds
- 254 closed settlements tracked through payout
- Every row carries a deadline, proof requirement, administrator, and official claim link
- Companion research: "Most Eligible People Never File" (SocArXiv), on how notice and deadline design keep claim rates low

Full dataset, bulk downloads, and a REST API: https://classactionhero.app/api/

## License

The settlement data served by this server is published by Class Action Hero under the Creative Commons Attribution 4.0 International License (CC BY 4.0). Attribution: "Data via Class Action Hero — https://classactionhero.app". Dataset DOI: 10.5281/zenodo.23463525.

Server code: see the LICENSE file in this repo.

## Contact

Class Action Hero · press@classactionhero.app · https://classactionhero.app
