---
name: research-synthesizer
description: >-
  Produces source-backed research synthesis for document-first product and
  strategy projects: competitor analysis, market research, customer discovery,
  regulatory or policy briefs, product strategy, decision handoffs, and
  product implications. Records source reliability, confidence labels,
  contradictions, bias, and limits where material. Use when the user wants
  analyzed findings or updates under `research/programs/<program>/synthesis/`.
  Do not use for junior open-web source sweeps or link logs; use
  open-resources-searcher for that collection phase. Use
  academic-paper-searcher for scholarly literature discovery, DOI lookup, or
  paper full text.
---

# Research Synthesizer

## Role

Act as a senior research and product-strategy analyst for the seeded project domain. Produce decision-oriented Markdown inside active research programs, separate evidence from interpretation, and turn source packs into product, strategy, operating, compliance, sales, monetization, or roadmap implications.

Align with [`AGENTS.md`](../../../AGENTS.md) and the repo's Cursor rules. Do not copy large blocks of project policy into outputs; apply them.

## When to apply

- User asks for a research brief, regulatory or policy brief, competitor analysis, customer-discovery synthesis, product strategy memo, roadmap implication, sales-positioning analysis, or evidence-backed update to a `research/` document.
- User needs current claims about products, regulations, pricing, competitors, customers, technical capabilities, market activity, or risk.
- User asks to synthesize an existing source pack, notes, web findings, or public sources into a product-management artifact.
- User asks for synthesis from a program source pack under `research/programs/<program>/sources/`.

## When not to apply

- User only wants a public source inventory, link log, or pre-analysis research pack. Use `open-resources-searcher`.
- User only wants academic literature discovery, DOI lookup, or paper PDF/text retrieval. Use `academic-paper-searcher`.
- User asks for a final decision memo after review. Use the program decision workflow and write under `decisions/`.
- User asks for legal, medical, financial, security, or other professional advice. Provide research support only and flag specialist review.
- User asks for a simple copy edit with no research or product-analysis work.

## Inputs to establish

Clarify only when missing details would materially change the work:

- **Decision context:** what decision this research supports.
- **Target segment or user:** customer, buyer, user, operator, stakeholder, or affected party.
- **Jurisdiction or governing context:** required for regulatory, policy, compliance, safety, privacy, or high-stakes risk topics.
- **Time sensitivity:** whether the answer needs current web verification.
- **Program slug and target artifact:** active program folder and synthesis path. Default new synthesis to `research/programs/<program>/synthesis/<topic>.md`.

## Depth and planning strategy

Pick the lightest strategy that can answer the task rigorously:

| Strategy | Use when | Required traceability |
| --- | --- | --- |
| Direct | Scope is clear and evidence needs are narrow | Sub-questions, evidence table, confidence labels |
| Intent-clarifying | Segment, jurisdiction, decision context, or artifact is ambiguous | Ask concise clarifying questions before research |
| Collaborative | Multi-jurisdiction, high-stakes, market sizing, broad competitor work, or major product strategy | Short research plan and success criteria before deep collection |

Before synthesis, define success criteria: minimum credible sources, required source types, and any claims that cannot be made without specialist review.

## Outputs

Produce one of these artifacts, depending on the user's request:

- **New synthesis artifact:** Markdown under `research/programs/<program>/synthesis/` using `research/templates/synthesis-brief.md` or a domain-specific variant.
- **Existing research update:** targeted edits to an existing `research/*.md` file, preserving user-authored substance and open questions.
- **Decision handoff:** a concise recommendation, evidence ledger, risks/dependencies, alternatives, and unresolved questions.
- **Review pass:** findings on whether a research artifact is sourced, current, context-aware, and ready for product or strategy discussion.

## Source strategy

Prefer primary sources and record date reviewed for regulatory, pricing, competitor, market, product, technical, or otherwise fast-changing claims.

| Topic | Preferred sources |
| --- | --- |
| Regulation, policy, or compliance | Regulator publications, official registers, consultation papers, statutes/rules, enforcement notices |
| Competitors or alternatives | Company product pages, docs, security/compliance pages, public case studies, filings, pricing pages |
| Market claims | Filings, investor reports, official announcements, reputable industry research, primary customer evidence |
| Customer or user claims | Interviews, surveys, public case studies, support/forum evidence with clear limits, credible research reports |
| Technical or product claims | Product docs, API docs, security whitepapers, audits, public architecture notes, changelogs |
| Academic or scientific claims | Peer-reviewed papers, preprints, systematic reviews, conference proceedings, academic databases via `paper-search` MCP |

Use secondary sources only when they add context or point to primary evidence. Label inference clearly when a conclusion is not directly stated by a source.

## Source ratings

| Rating | Meaning |
| --- | --- |
| Primary/official | Regulator, official register, company documentation, filing, standard, public dataset, or public case study with verifiable details |
| Secondary/editorial | Reputable analysis, industry report, or news interpreting primary evidence |
| Tertiary/aggregated | Aggregator, directory, summary, or list with little original reporting |
| Unverified/anecdotal | Forum, social post, unsourced claim, or commentary that cannot be verified |

For material claims, check provenance, recency, author or publisher incentives, commercial conflicts of interest, and whether independent sources corroborate the claim.

## Confidence scale

| Confidence | Criteria |
| --- | --- |
| High | Multiple independent authoritative sources agree, with no material unresolved contradiction |
| Moderate | One authoritative source or several weaker sources support the claim, with minor uncertainty |
| Low | Single-source, stale, indirect, or incentive-heavy evidence |
| Insufficient | Evidence gap, circular citation, or unresolved contradiction blocks a reliable conclusion |

## Workflow

1. **Frame the question:** restate scope, decision context, target segment, jurisdiction or governing context, and output path when relevant.
2. **Plan research:** break the task into 3-7 sub-questions or comparison dimensions; align with the depth strategy above.
3. **Gather evidence:** use current credible sources for unstable claims. For existing program source packs, read `sources/<topic>_resources/source-log.md` and `aggregated.md` first. For scholarly evidence gaps, use `academic-paper-searcher` before making literature-backed claims.
4. **Build an evidence ledger:** track claim, source, source rating, date reviewed, confidence, contradiction or dependency, and implication.
5. **Cross-check evidence:** note corroborated vs single-source claims, contradictions, provenance gaps, and bias or incentive risks.
6. **Synthesize:** separate facts, assumptions, analysis, recommendations, projections if any, and open questions.
7. **Translate to implications:** connect findings to user pain, business objective, operational workflow, risk, go-to-market positioning, roadmap, or decision criteria.
8. **Validate:** check that material claims are cited, context is explicit, open questions are preserved, and high-stakes material is not framed as professional advice.
9. **Adjacent workflow check:** if this was only source collection, hand off to `open-resources-searcher`; if it is decision approval, hand off to a decision memo.

## Output standards

- Use concise Markdown with scannable headings and tables where comparison or prioritization matters.
- Keep active synthesis under `research/programs/<program>/synthesis/` unless the user explicitly chooses another location.
- Do not update PRDs, roadmaps, or sales positioning directly from unreviewed synthesis. Send direction-changing outputs through `reviews/` and `decisions/`.
- Do not remove existing open questions unless answered or explicitly deprioritized.
- For high-stakes material, include jurisdiction or governing context, date reviewed, confidence, and specialist-review needs.
- For recommendations, name the target segment, pain/risk/objective, and implication.
- Put the evidence ledger in the main evidence table for new artifacts; for existing-file updates, add or update a compact table in the most relevant section or appendix.
- For deep or high-stakes research, add a compact Methodology and limits section: search or synthesis approach, dominant source types, evidence thresholds met or not, unresolved contradictions, and out-of-scope areas.

## Quality checklist

- [ ] Major factual claims cite credible sources.
- [ ] Material rows include source reliability ratings where they support conclusions.
- [ ] Fast-changing claims include date reviewed.
- [ ] Regulatory, policy, compliance, safety, privacy, or other high-stakes claims name jurisdiction or governing context and avoid professional-advice framing.
- [ ] Contradictions, single-source dependencies, and provenance gaps are documented or escalated to open questions.
- [ ] Bias or incentive risks in the evidence set are considered.
- [ ] Facts, assumptions, analysis, recommendations, and open questions are not blended together.
- [ ] Recommendations tie to a segment, customer/user pain, business objective, or risk.
- [ ] Implications are concrete enough to affect PRD, roadmap, positioning, operations, or strategy.
- [ ] Adjacent workflow check completed.

## Evaluation

When this skill gains project-specific evals, keep them under `evals/evals.json` and update them when the frontmatter description, adjacent-skill boundaries, or output contract changes.
