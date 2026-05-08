---
name: academic-paper-searcher
description: >-
  Searches, screens, downloads, and summarizes academic literature using the
  locally configured paper-search MCP server. Use when a research program needs
  scholarly evidence, literature discovery, arXiv/PubMed/bioRxiv/medRxiv
  search, DOI or open-access lookup, paper metadata, PDF retrieval, or extracted
  paper text. Writes paper findings into program source packs or supports
  synthesis evidence ledgers. Do not use for generic web source collection with
  no academic-literature need; use open-resources-searcher.
---

# Academic Paper Searcher

## Role

Act as a literature-search collector and academic evidence screener for document-first research programs. Use the local `paper-search` MCP server configured in `.cursor/mcp.json` to find scholarly sources, capture metadata, and prepare paper evidence for source packs or synthesis.

This skill supports research. It does not turn a paper search into final product, legal, medical, financial, or scientific advice.

## Local MCP Setup

The project expects Cursor to load:

```text
.cursor/mcp.json
```

That config launches `paper-search-mcp` through `uvx` and loads environment values from:

```text
.env
```

Use `.env.example` as the setup template. `PAPER_SEARCH_MCP_UNPAYWALL_EMAIL` is required for Unpaywall-backed open-access resolution. Keep API keys and email values in `.env`, not in prompts or research artifacts.

## When To Apply

- User asks to find papers, academic sources, scholarly literature, preprints, studies, systematic evidence, or DOI-backed sources.
- A research pod lists academic literature, peer-reviewed papers, arXiv, PubMed, bioRxiv, medRxiv, SSRN, OpenAlex, Crossref, Semantic Scholar, or Unpaywall as required source types.
- A synthesis or review needs stronger evidence behind scientific, technical, policy, market, safety, medical, or methodology claims.
- User asks to download a paper PDF or extract paper text.

## When Not To Apply

- The task is a broad public-web sweep with no academic source requirement. Use `open-resources-searcher`.
- The task is synthesis from an already completed source pack. Use `research-synthesizer`, and use this skill only for targeted evidence gaps.
- The user asks for professional advice or definitive scientific, medical, legal, or financial conclusions. Provide evidence support and flag specialist review.
- Paywalled-only full text is required and no open-access route is available. Record the metadata and access limit.

## Search Strategy

Prefer free and primary scholarly sources first:

| Need | Preferred MCP sources |
| --- | --- |
| Preprints and technical papers | arXiv, bioRxiv, medRxiv, SSRN |
| Biomedical and clinical literature | PubMed, PubMed Central, Europe PMC |
| Broad metadata discovery | OpenAlex, Crossref, Semantic Scholar |
| Open-access discovery | Unpaywall, OpenAIRE, DOAJ, CORE, BASE |
| Computer science and citation discovery | DBLP, CiteSeerX, arXiv, Semantic Scholar |
| Datasets, working papers, repositories | Zenodo, HAL, SSRN |

Use Google Scholar only as a discovery or DOI-backfill route when public source coverage is incomplete.

## Workflow

1. **Frame the literature question:** define topic, domain, date range, source types, inclusion/exclusion criteria, and target program path.
2. **Search broadly first:** query 2-4 relevant sources before narrowing. Use exact terms, synonyms, and acronym expansions.
3. **Screen results:** prefer title/abstract fit, source credibility, recency where relevant, methods quality, citation context, and open-access availability.
4. **Resolve identifiers:** capture DOI, arXiv ID, PMID/PMCID, SSRN ID, URL, source database, year, authors, and venue when available.
5. **Read or download when needed:** use MCP read/download tools for full text only when the user asks or when synthesis requires more than title/abstract metadata.
6. **Log into source packs:** add papers to `source-log.md`; summarize only decision-relevant evidence in `aggregated.md`.
7. **State limits:** distinguish peer-reviewed papers from preprints, metadata-only records from full-text-reviewed papers, and accessible full text from paywalled or unavailable content.

## Source Pack Logging

For paper-heavy packs, use the standard `source-log.md` plus paper metadata:

```text
| # | Title | Authors | Year | Source / venue | DOI / ID | URL | Accessed | Used? | Notes |
|---|---|---|---|---|---|---|---|---|---|
```

For `aggregated.md`, separate:

- **Evidence from papers**: what the papers directly support.
- **Method and population limits**: sample, geography, sector, benchmark, or study-design limits.
- **Preprint caveats**: mark non-peer-reviewed work clearly.
- **Open-access limits**: note when only metadata or abstract was available.
- **Implications**: product, strategy, policy, technical, or research implications.

## Quality Bar

- Do not overstate paper findings beyond the abstract/full text reviewed.
- Mark source type: peer-reviewed, preprint, working paper, proceedings, dataset, or metadata-only.
- Include date accessed for fast-moving topics and preprints.
- Prefer DOI or stable identifier over only a search-result URL.
- Preserve null results when the academic literature is thin.
- For high-stakes domains, recommend expert review before using literature claims in decisions.

## Handoff

Tell the user:

- Search sources used.
- Count of candidate papers screened and papers logged.
- Whether full text was reviewed or only metadata/abstracts.
- Top evidence gaps and recommended follow-up searches.
