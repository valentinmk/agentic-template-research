# Research Plan: [Program Name]

## Execution Order

| Step | Pod | Stage | Inputs | Output | Acceptance gate |
| --- | --- | --- | --- | --- | --- |
| 1 |  | Source collection |  | `sources/<topic>_resources/` | Source pack has README, source-log, aggregated notes, coverage limits |
| 2 |  | Synthesis | Source pack | `synthesis/<topic>.md` | Material claims trace to sources or are labeled as inference |
| 3 |  | Review | Synthesis brief | `reviews/<topic>-review.md` | Findings graded and readiness stated |
| 4 |  | Decision | Synthesis + review | `decisions/<topic>-decision.md` | Recommendation, alternatives, risks, and downstream updates stated |

## Handoff Rules

- Collector pods create source packs only.
- Synthesizer pods use source packs before adding new sources.
- Critic pods review; they do not silently rewrite synthesis.
- Decision-owner pods cite reviewed synthesis and review artifacts.
- Downstream PRD, roadmap, sales, strategy, or implementation changes require a decision memo.

## Acceptance Gates

| Gate | Required evidence |
| --- | --- |
| Source pack ready | `README.md`, `source-log.md`, `aggregated.md`, coverage notes, gaps |
| Synthesis ready | Evidence table, confidence labels, facts separated from analysis, open questions |
| Review ready | P1-P4 findings, verification mode, readiness call |
| Decision ready | Recommendation, rationale, alternatives, risks, dependencies, downstream updates |

## Risks And Open Questions

-
