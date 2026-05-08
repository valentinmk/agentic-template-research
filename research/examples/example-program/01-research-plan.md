# Research Plan: Support Quality Evaluation

> Synthetic example for template demonstration. Do not treat as evidence.

## Execution Order

| Step | Pod | Stage | Inputs | Output | Acceptance gate |
| --- | --- | --- | --- | --- | --- |
| 1 | Evaluation methods | Source collection | Example research question | `sources/evaluation-methods_resources/` | Source pack has README, source-log, aggregated notes, coverage limits |
| 2 | Evaluation methods | Synthesis | Source pack | `synthesis/evaluation-methods.md` | Findings distinguish facts, assumptions, implications, and open questions |
| 3 | Evaluation methods | Review | Synthesis brief | `reviews/evaluation-methods-review.md` | Findings graded and readiness stated |
| 4 | Evaluation methods | Decision | Synthesis + review | `decisions/evaluation-methods-decision.md` | Recommendation, alternatives, risks, and downstream updates stated |

## Handoff Rules

- Collector creates a source pack only.
- Synthesizer turns collected evidence into implications.
- Critic reviews the synthesis without rewriting it.
- Decision owner cites the synthesis and review before authorizing downstream work.

## Acceptance Gates

| Gate | Required evidence |
| --- | --- |
| Source pack ready | `README.md`, `source-log.md`, `aggregated.md`, coverage notes, gaps |
| Synthesis ready | Evidence table, confidence labels, facts separated from analysis, open questions |
| Review ready | P1-P4 findings, verification mode, readiness call |
| Decision ready | Recommendation, rationale, alternatives, risks, dependencies, downstream updates |

## Risks And Open Questions

- The example uses illustrative source rows only.
- A real project must validate sources and update dates.
