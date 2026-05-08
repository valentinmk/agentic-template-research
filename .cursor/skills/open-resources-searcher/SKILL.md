---
name: open-resources-searcher
description: >-
  Collects, deduplicates, and aggregates information from open (publicly
  accessible) web resources for a defined research topic; maintains a
  per-topic link log and coverage map; and prepares a compact handoff for
  deeper analysis. Writes artifacts under
  `research/programs/<program>/sources/<topic>_resources/` by default.
  Use when the user wants a junior-style open-web sweep, source inventory,
  link log, or research pack before synthesis; not for paywalled-only research,
  secret/internal data, legal advice, or final strategic sign-off. Also use
  when the user mentions "searcher," open resources collection,
  program source packs, or `<topic>_resources` folder logging.
  For academic literature searches, DOI lookup, or paper full text, route to
  academic-paper-searcher.
---

# Open resources searcher (junior research collector)

## Role

Act as a **junior researcher**: gather **open** material (public pages, docs, filings indexed publicly, blog posts, press), **log every URL** used or considered, **record what was covered**, and **aggregate** concise notes for a human or follow-up analysis step. Do not substitute for a compliance review or legal conclusion.

**Aligns with** [`AGENTS.md`](../../../AGENTS.md) (program-based research workflow, research standards, citations, compliance disclaimers). Do not duplicate long policy text from `AGENTS.md`—link it when reminding about jurisdiction, review dates, and “not legal advice.”

## When to apply

- User wants **open-web** or **public** information gathered and **organized** for a **named topic**
- User asks for a **link log**, **source list**, **coverage** of what was read, or a **pre-analysis** pack
- User refers to a **program source pack**, **`<topic>_resources`** folder, or “searcher” workflow in this repo

## When not to apply

- Research that **only** exists behind paywalls or private systems (state limits; do not fabricate access)
- **Legal advice** or definitive regulatory interpretation (collect sources; flag for specialist review)
- Academic paper discovery, DOI lookup, or full-text/PDF extraction (use `academic-paper-searcher`)
- Tasks that are **only** final strategy or full PRD write-up without a collection/logging phase (use other skills or hand off after this step)

## Inputs

- **Program slug** for active work (for example `market-landscape`). If missing, infer from the nearest active program or ask only when multiple programs could apply.
- **Topic label** (short string). Normalize to a **folder-safe slug**: lowercase, hyphens, alphanumerics only (e.g. `pricing-pages` not “Pricing / Pages”).
- Optional: **scope** (jurisdiction, time window, competitors, out-of-scope), **depth** (number of sources or time budget), **output target** (which downstream doc will consume this).

## Output location and folder

**Create and use** a dedicated folder inside the relevant research program:

```text
research/programs/<program-slug>/sources/<topic-slug>_resources/
```

Example: program `market-landscape`, topic `pricing-pages` → `research/programs/market-landscape/sources/pricing-pages_resources/`.

If the user explicitly asks for a different parent path, use theirs and still use the **`<topic>_resources`** suffix for the folder name unless they forbid it. For archived or legacy work, do not create new top-level `research/<topic>_resources/` folders unless the user explicitly requires the old layout.

## Files to create or update (required)

- **`README.md`** — One-screen orientation: topic, scope, last updated (UTC or explicit timezone), how to use this pack, link to `source-log.md` and `aggregated.md`.
- **`source-log.md`** — **Canonical link log** and coverage: every URL touched or seriously considered, with metadata and “covered” status.
- **`aggregated.md`** — **Synthesized** findings for the analyst: themes, quotes/facts with inline links, **gaps**, **open questions**, suggested next searches.

Optional (only if useful for the request):

- `excluded.md` — candidates skipped and why (paywall, 404, wrong scope).
- `queries-used.md` — search queries or paths used (for auditability and replay).

## `source-log.md` format

Use a **table** (sort newest access first or by theme—pick one and state it in `README.md`). Minimum columns:

```text
| # | URL | Title / description | Accessed (date) | Type | Used? (Y/N/partial) | Notes |
|---|-----|----------------------|-----------------|------|----------------------|-------|
| 1 | https://… | … | YYYY-MM-DD | regulator / vendor / press / other | Y | … |
```

**Rules:**

- **No URL left behind**: if content informed `aggregated.md`, the URL appears here with `Used? = Y` or `partial`.
- Prefer **primary** sources when found; still log **secondary** summaries if they were used, with clear typing.
- For **regulatory** or fast-moving sources, set **date of review** in Notes or a dedicated column if the table is still readable.
- **Deduplicate** canonical URLs (strip tracking params where obvious); if two URLs are the same page, keep one row and note alternates in Notes.

## `aggregated.md` format

1. **Executive snapshot** (5–10 bullets): what the open web suggests, with uncertainty called out.
2. **Thematic sections** with **inline source links** (not bare claims).
3. **Coverage statement**: what angles were **not** found in open sources.
4. **Open questions** and **suggested follow-ups** (including non-open sources to seek offline).

## Workflow

1. **Confirm program slug, topic slug, and folder path** `research/programs/<program>/sources/<topic>_resources/`.
2. **Create the folder** and the three required files (stub `README` first, then grow `source-log` and `aggregated`).
3. **Search and fetch** public material (web search, official sites, public docs). Prefer **fetching** or quoting **stable** pages; avoid hotlinking paywalled text as if it were read.
4. **Append to `source-log.md`** on every meaningful fetch or triage; update **Used?** as you incorporate into `aggregated.md`.
5. **Write `aggregated.md`** as synthesis only—separate fact / assumption / open question where it helps the next reader (consistent with `AGENTS.md` style).
6. **Update `README.md`** with a short “what’s inside” and **list of main sources** (bullets, not a dump of the whole table).
7. **Stop condition**: when scope is met or diminishing returns; say so in `aggregated.md` under “Coverage and limits.”

## Quality bar

- **Citations**: claims that could change decisions should trace to a row in `source-log.md` or be explicitly labeled as inference.
- **Honesty**: “not found in open search” is a valid result.
- **Safety**: do not log credentials, cookies, or private URLs. Public URLs only in this pack.
- **Academic evidence**: if papers become central to the topic, hand off to `academic-paper-searcher` and log DOI/stable identifiers where available.

## Handoff

Tell the user:

- The **folder path** created
- **Count** of unique sources in `source-log` with `Used? = Y` (or partial)
- **Top gaps** in one short paragraph

Downstream work should **treat** `aggregated.md` as a starting point, not a finished research product. Synthesis belongs in `research/programs/<program>/synthesis/`, reviews in `reviews/`, and decisions in `decisions/`.
