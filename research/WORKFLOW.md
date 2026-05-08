# End-To-End Research Workflow

This guide explains how to define a new research program, execute research through agent pods, and turn the finished work into a brief, decision memo, and full report.

## Workflow Diagram

```mermaid
flowchart TD
    A["Define project profile<br/>AGENTS.md + project charter"] --> B["Create research program<br/>research/programs/&lt;program&gt;/"]
    B --> C["Write backlog<br/>00-backlog.md"]
    C --> D["Write research plan<br/>01-research-plan.md"]
    D --> E["Run collector pods<br/>sources/&lt;topic&gt;_resources/"]
    E --> F["Run synthesizer pods<br/>synthesis/&lt;topic&gt;.md"]
    F --> G["Run critic reviews<br/>reviews/&lt;topic&gt;-review.md"]
    G --> H{"Decision-ready?"}
    H -- "No" --> I["Add follow-up pods<br/>or revise synthesis"]
    I --> E
    H -- "Yes" --> J["Write decision memo<br/>decisions/&lt;topic&gt;-decision.md"]
    J --> K["Create brief<br/>short stakeholder summary"]
    J --> L["Create full report<br/>complete evidence-backed narrative"]
    K --> M["Downstream work<br/>PRD, roadmap, sales, strategy"]
    L --> M
```

## 1. Define The Project

Before creating programs, update the project context.

Use:

- `AGENTS.md` — durable project rules, domain profile, research standards, product standards, and risk guidance.
- `research/templates/project-charter.md` — optional project-level setup artifact.

Minimum project definition:

| Field | What to write |
| --- | --- |
| Product / market area | The domain being researched |
| Primary research objective | What the research should help decide |
| Target users / customers | Who the product, strategy, or decision affects |
| Stakeholders | Buyers, users, approvers, operators, or affected teams |
| Key topics | Market, product, technical, risk, regulatory, customer, or academic areas |
| Jurisdictions / markets | Required when research touches regulated or location-specific claims |
| Out of scope | What agents should not research or decide |

## 2. Create A New Program

Create:

```text
research/programs/<program-slug>/
  README.md
  00-backlog.md
  01-research-plan.md
  sources/
  synthesis/
  reviews/
  decisions/
  briefs/
  reports/
```

Start from:

- `research/templates/program-readme.md`
- `research/templates/program-backlog.md`
- `research/templates/research-plan.md`
- `research/WORKFLOW.md`

Program definition checklist:

- Primary question is clear.
- Decision context is explicit.
- Audience is named.
- In-scope and out-of-scope areas are defined.
- Required outputs are listed.
- Backlog pods are small enough for separate agents or separate chat runs.

## 3. Write The Backlog

Use:

```text
research/programs/<program>/00-backlog.md
```

Each backlog row should define one research pod.

| Field | Meaning |
| --- | --- |
| Priority | P1, P2, P3, or later |
| Pod | Short topic name |
| Research question | The question the pod answers |
| Decision supported | What decision this evidence will support |
| Target source pack | `sources/<topic>_resources/` |
| Target synthesis | `synthesis/<topic>.md` |
| Status | Backlog, collecting, synthesizing, review, decision-ready, blocked, done |

Good pod scope:

- One topic.
- One evidence pack.
- One synthesis artifact.
- Clear handoff to review or decision.

Bad pod scope:

- "Research the whole market."
- "Write strategy and PRD."
- "Find everything relevant."

## 4. Write The Research Plan

Use:

```text
research/programs/<program>/01-research-plan.md
```

The plan defines execution order and gates.

At minimum, include:

- Pod order.
- Source requirements.
- Handoff rules.
- Acceptance gates.
- Dependencies between pods.
- Stop conditions.

Use this rule: no synthesis before a matching source pack exists, no decision memo before review, and no downstream PRD/roadmap/sales work before a decision memo.

## 5. Execute Collector Pods

Collector pods create source packs only.

Use `open-resources-searcher` for public web collection.

Use `academic-paper-searcher` when scholarly literature, DOI lookup, papers, or full text matter.

Target path:

```text
research/programs/<program>/sources/<topic>_resources/
```

Required files:

```text
README.md
source-log.md
aggregated.md
```

Collector output should answer:

- What was searched?
- What sources were reviewed?
- Which sources were used?
- What was not found?
- What coverage limits remain?
- What should the synthesizer inspect first?

Collector prompt:

```text
Use the open-resources-searcher workflow.
Program: <program-slug>.
Pod: <topic>.
Create a source pack at research/programs/<program-slug>/sources/<topic-slug>_resources/.
Only collect and aggregate public sources. Do not write final recommendations.
```

Academic collector prompt:

```text
Use the academic-paper-searcher workflow.
Program: <program-slug>.
Pod: <topic>.
Search academic literature with the local paper-search MCP.
Create or update a source pack at research/programs/<program-slug>/sources/<topic-slug>_resources/.
Log title, authors, year, source, DOI or stable ID, URL, accessed date, and whether full text or only metadata/abstract was reviewed.
Do not write final recommendations.
```

## 6. Execute Synthesizer Pods

Synthesizer pods turn source packs into decision-oriented briefs.

Use:

```text
research/programs/<program>/synthesis/<topic>.md
```

Start from:

```text
research/templates/synthesis-brief.md
```

Synthesis should include:

- Executive summary.
- Key findings.
- Evidence table.
- Facts.
- Assumptions.
- Analysis.
- Product, strategy, or operating implications.
- Open questions.
- Contradictions and provenance gaps.
- Methodology and limits.
- Sources.

Synthesizer prompt:

```text
Use the research-synthesizer workflow.
Read research/programs/<program-slug>/sources/<topic-slug>_resources/source-log.md and aggregated.md.
Write a synthesis brief at research/programs/<program-slug>/synthesis/<topic-slug>.md.
Separate facts, assumptions, analysis, implications, confidence, contradictions, and open questions.
```

## 7. Execute Critic Reviews

Critic pods review synthesis quality and decision-readiness.

Use:

```text
research/programs/<program>/reviews/<topic>-review.md
```

Start from:

```text
research/templates/critic-review.md
```

Review should check:

- Evidence quality.
- Citation support.
- Source credibility.
- Date reviewed for fast-changing claims.
- Logic from evidence to implication.
- Risk and compliance sensitivity.
- Unsupported claims.
- Open questions.
- Readiness.

Critic prompt:

```text
Use the research-critic workflow.
Review research/programs/<program-slug>/synthesis/<topic-slug>.md.
Write findings for evidence quality, unsupported claims, source reliability, logic gaps, risk sensitivity, and decision-readiness.
Target review path: research/programs/<program-slug>/reviews/<topic-slug>-review.md.
```

## 8. Write Decision Memos

Decision memos authorize downstream work.

Use:

```text
research/programs/<program>/decisions/<topic>-decision.md
```

Start from:

```text
research/templates/decision-memo.md
```

Decision memo should include:

- Recommendation.
- Rationale.
- Evidence base.
- Alternatives.
- Risks and dependencies.
- Open questions.
- Downstream updates.

Decision-owner prompt:

```text
Use the reviewed synthesis and review artifact for <topic>.
Write a decision memo at research/programs/<program-slug>/decisions/<topic-slug>-decision.md.
Do not update PRD, roadmap, sales, or implementation plans yet. State downstream updates separately.
```

## 9. Produce A Brief After Research

A brief is the short stakeholder-facing output.

Use a brief when the audience needs the answer, confidence, and next action without all source detail.

Recommended length: 1-3 pages.

Target path:

```text
research/programs/<program>/briefs/<brief-name>.md
```

Start from:

```text
research/templates/brief.md
```

Brief structure:

```text
# Brief: <Topic>

## Answer

## Why It Matters

## Key Findings

## Confidence

## Decision / Recommendation

## Risks And Open Questions

## Sources And Inputs
```

Brief inputs:

- Relevant synthesis files.
- Relevant reviews.
- Relevant decision memos.
- Source packs only when the brief needs traceability beyond the synthesis.

Brief prompt:

```text
Create a short stakeholder brief for <program/topic>.
Use the reviewed synthesis, review artifact, and decision memo under research/programs/<program-slug>/.
Write the brief at research/programs/<program-slug>/briefs/<brief-name>.md.
Keep it concise.
Include answer, key findings, confidence, recommendation, risks, open questions, and source/input links.
Do not introduce new claims that are not in the reviewed artifacts.
```

## 10. Produce A Full Report After Research

A full report is the complete evidence-backed narrative.

Use a full report when the audience needs context, method, evidence, tradeoffs, and downstream implications.

Target path:

```text
research/programs/<program>/reports/<report-name>.md
```

Start from:

```text
research/templates/final-report.md
```

Full report inputs:

- Program README.
- Backlog and research plan.
- All relevant source packs.
- All relevant synthesis briefs.
- All relevant reviews.
- Decision memos.

Full report should include:

- Executive summary.
- Research questions.
- Methodology.
- Evidence base.
- Findings.
- Analysis.
- Decisions and recommendations.
- Product, strategy, or operating implications.
- Risks and dependencies.
- Open questions.
- Source index.

Full report prompt:

```text
Create a full research report for <program-slug>.
Use the program README, backlog, research plan, source packs, synthesis briefs, reviews, and decision memos.
Write the report at research/programs/<program-slug>/reports/<report-name>.md.
Separate facts, assumptions, analysis, recommendations, and open questions.
Do not introduce new claims unless they are clearly labeled as new and sourced.
Include methodology, evidence quality, confidence, contradictions, decisions, implications, risks, and source index.
```

## Completion Checklist

Before research is considered done:

- [ ] Program README states scope and decision context.
- [ ] Backlog pods have statuses.
- [ ] Research plan gates are satisfied or explicitly waived.
- [ ] Each material topic has a source pack.
- [ ] Source packs have `README.md`, `source-log.md`, and `aggregated.md`.
- [ ] Synthesis briefs cite source packs.
- [ ] Reviews state verification mode and readiness.
- [ ] Decision memos cite reviewed synthesis and review artifacts.
- [ ] Brief is created if stakeholders need a concise output.
- [ ] Full report is created if the program needs a complete narrative.
- [ ] Open questions are preserved or moved into a follow-up backlog.
