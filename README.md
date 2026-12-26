# Class Action Hero MCP Server

A Model Context Protocol (MCP) server for the Class Action Hero open dataset of U.S. class action settlements. It gives AI assistants and MCP clients live access to every open settlement we track: claim deadlines, fund sizes, proof requirements, official claim links, and, for closed cases, whether the money has actually been paid out.

The server is hosted. There is nothing to install and no API key is needed for the free tools.

**Endpoint:** https://mcp.classactionhero.app/ (Streamable HTTP, JSON-RPC 2.0, MCP protocols 2025-11-25, 2025-06-18, 2025-03-26)

**Registry:** `app.classactionhero/mcp` in the official MCP Registry, version 1.1.1.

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
| `check_breach` | Check whether a company or breach is tied to an open settlement or a tracked data breach case. |
| `verify_settlement_site` | Verify a settlement by name or official claim site URL against the open and closed dataset. Built for "is this settlement website legit" checks. |
| `check_eligibility` | Match a plain description of what someone bought, used, or had happen against open settlements. Full depth with a Pro API key. |

All tools are read only. The live dataset behind them is refreshed several times a day. Current counts are published at https://classactionhero.app/api/stats-snapshot.json and the tracker itself is at https://classactionhero.app/.

## The dataset

- Every open U.S. settlement currently accepting claims, plus closed settlements tracked through payout
- Every row carries a deadline, proof requirement, administrator, and official claim link where published
- Fund figures are total settlement funds, never per person payout estimates
- Companion research: "Most Eligible People Never File", on how notice and deadline design keep claim rates low. DOI: 10.5281/zenodo.25392744

Full dataset, bulk downloads, and a REST API: https://classactionhero.app/api/
Free API key (1,000 requests/day): https://classactionhero.app/api/#free-key
Dataset mirror repo: https://github.com/classactionhero/open-settlements-dataset
Hugging Face mirror: https://huggingface.co/datasets/classactionhero/open-settlements
Kaggle mirror: https://www.kaggle.com/datasets/class-action-hero/class-action-hero-open-settlements-dataset

## License

Two licenses, split by what they cover:

- **Code and MCP connection files: MIT.** The server code and the public MCP connection files in this repository, including `server.json`, `glama.json`, and `smithery.yaml`, are released under the MIT License. See the [LICENSE](LICENSE) file in this repo.
- **Settlement data: CC BY 4.0.** The settlement data served by this server is published by Class Action Hero under the Creative Commons Attribution 4.0 International License (CC BY 4.0), including commercial use with attribution. Attribution: "Data via Class Action Hero — https://classactionhero.app". Dataset DOI: 10.5281/zenodo.23463525.
- **Hosted implementation: private.** The production server at mcp.classactionhero.app is hosted by Class Action Hero. Its implementation is not in this repository and remains proprietary. The MIT License covers only the files in this repo.

## Citation

Class Action Hero. Open Settlements Dataset (continuously updated). DOI: 10.5281/zenodo.23463525. https://classactionhero.app/api/

## Contact

Class Action Hero · press@classactionhero.app · https://classactionhero.app

- Fund figures are total settlement funds, never per person payout estimates
- Companion research: "Most Eligible People Never File", on how notice and deadline design keep claim rates low. DOI: 10.5281/zenodo.25392744

Full dataset, bulk downloads, and a REST API: https://classactionhero.app/api/
Free API key (1,000 requests/day): https://classactionhero.app/api/#free-key
Dataset mirror repo: https://github.com/classactionhero/open-settlements-dataset
Hugging Face mirror: https://huggingface.co/datasets/classactionhero/open-settlements
Kaggle mirror: https://www.kaggle.com/datasets/class-action-hero/class-action-hero-open-settlements-dataset

## License

The settlement data served by this server is published by Class Action Hero under the Creative Commons Attribution 4.0 International License (CC BY 4.0), including commercial use with attribution. Attribution: "Data via Class Action Hero — https://classactionhero.app". Dataset DOI: 10.5281/zenodo.23463525.

Server code: see the LICENSE file in this repo.

## Citation

Class Action Hero. Open Settlements Dataset (continuously updated). DOI: 10.5281/zenodo.23463525. https://classactionhero.app/api/

## Contact

Class Action Hero · press@classactionhero.app · https://classactionhero.app
