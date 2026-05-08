# MCP Setup

This project includes a Cursor MCP server for academic paper search:

```text
.cursor/mcp.json
```

It runs:

```text
uvx --with paper-search-mcp==0.1.3 python -m paper_search_mcp.server
```

## Requirements

On a new host, install:

- Cursor or another MCP client that can read `.cursor/mcp.json`
- `uv` / `uvx` on `PATH`
- Network access for the first run so `uvx` can download `paper-search-mcp`

Check:

```bash
uvx --version
```

## Environment

Copy the example env file:

```bash
cp .env.example .env
```

Set:

```env
PAPER_SEARCH_MCP_UNPAYWALL_EMAIL=you@example.com
```

Optional keys can improve coverage or rate limits:

```env
PAPER_SEARCH_MCP_SEMANTIC_SCHOLAR_API_KEY=
PAPER_SEARCH_MCP_CORE_API_KEY=
PAPER_SEARCH_MCP_GOOGLE_SCHOLAR_PROXY_URL=
PAPER_SEARCH_MCP_ZENODO_ACCESS_TOKEN=
PAPER_SEARCH_MCP_IEEE_API_KEY=
PAPER_SEARCH_MCP_ACM_API_KEY=
```

Keep `.env` local. Do not commit real keys or personal emails unless the project policy allows it.

## Verify

Restart Cursor after editing `.cursor/mcp.json` or `.env`.

Then test a paper search through the MCP client. A working server should expose paper-search tools for sources such as arXiv, PubMed, bioRxiv, medRxiv, Crossref, OpenAlex, Semantic Scholar, and Unpaywall.

## Portability Note

The current config pins `paper-search-mcp==0.1.3` for reproducibility. To update later, change the pinned version in `.cursor/mcp.json`:

```json
"args": [
  "--with",
  "paper-search-mcp==<version>",
  "python",
  "-m",
  "paper_search_mcp.server"
]
```
