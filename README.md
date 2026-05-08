# Research Product Agenting Template

This is a document-first template for research-heavy product and strategy projects.

Use it to seed a new project where agents or humans need to run evidence collection, synthesis, critique, and decision handoff before creating PRDs, roadmaps, positioning, or implementation plans.

## What This Template Provides

- A stable research operating model under `research/programs/<program>/`
- Source-pack, synthesis, review, and decision-memo separation
- Reusable templates for program charters, pod briefs, source packs, synthesis, reviews, and decisions
- Local agent skills for open-source collection, academic paper search, research synthesis, review, and skill authoring
- Project guidance in `AGENTS.md` that can be customized for any domain
- Cursor MCP config for `paper-search-mcp` academic literature search

## Seed A New Project

1. Copy this repository into a new project folder.
2. Update `AGENTS.md`, especially the `Project Profile` section.
3. Update this `README.md` with the new project name and active programs.
4. Create the first program under `research/programs/<program>/` using `research/templates/program-readme.md`.
5. Add initial research pods to `00-backlog.md` using `research/templates/program-backlog.md`.
6. Define sequencing and acceptance gates in `01-research-plan.md` using `research/templates/research-plan.md`.
7. Run collector pods before synthesis, critic review before decision memos, and decision memos before PRDs or roadmap changes.

## Current Structure

```text
research/
  README.md
  programs/
    <program>/
      README.md
      00-backlog.md
      01-research-plan.md
      sources/
      synthesis/
      reviews/
      decisions/
      briefs/
      reports/
  templates/
  archive/
.cursor/skills/
.cursor/rules/
```

Important entry points:

- `AGENTS.md` defines the domain profile, research standards, product-management standards, and agent workflow.
- `research/README.md` explains the research operating model.
- `research/WORKFLOW.md` explains the end-to-end process from program definition to brief and full report.
- `research/templates/` contains reusable templates for project and program setup.
- `research/examples/` contains synthetic examples that demonstrate the workflow shape.
- `.cursor/skills/` contains reusable agent workflows.
- `.cursor/mcp.json` configures the local `paper-search` MCP server.
- `research/archive/` is for prior work or imported seed evidence, not active project structure.

## Academic Paper Search MCP

This template includes a Cursor MCP config for academic literature search:

```text
.cursor/mcp.json
```

It launches `paper-search-mcp` through `uvx` and loads secrets from `.env`. See [.cursor/MCP_SETUP.md](.cursor/MCP_SETUP.md) for new-host setup.

Use the `academic-paper-searcher` workflow when a program needs papers, preprints, DOI lookup, PubMed/arXiv-style search, PDF retrieval, or extracted paper text. Paper results should be logged into the relevant program source pack before synthesis.

## Program Workflow

| Stage | Owner role | Output location | Purpose |
| --- | --- | --- | --- |
| Backlog and planning | Program owner | `research/programs/<program>/00-backlog.md`, `01-research-plan.md` | Define questions, pod boundaries, acceptance gates, and dependencies |
| Source collection | Collector pod | `research/programs/<program>/sources/<topic>_resources/` | Gather public sources, log URLs, record coverage, and prepare notes |
| Synthesis | Synthesizer pod | `research/programs/<program>/synthesis/` | Convert source packs into decision-oriented research briefs |
| Critique | Critic pod | `research/programs/<program>/reviews/` | Review evidence quality, logic, unsupported claims, and readiness |
| Decision handoff | Decision owner | `research/programs/<program>/decisions/` | Make or document decisions after synthesis and review |
| Product output | Product owner | Domain-specific artifact path | Update PRD, roadmap, sales, strategy, or implementation plans only after a decision memo |

For the full end-to-end procedure, including diagrams and report outputs, see [research/WORKFLOW.md](research/WORKFLOW.md).

## Examples

See `research/examples/example-program/` for a compact synthetic example of one complete program flow. Example content is not evidence and should not be used as product direction.

## Manual Mode

Use manual mode when you want to drive research through chat, one role at a time.

Collector pod:

```text
Use the open-resources-searcher workflow.
Program: <program-slug>.
Pod: <topic>.
Create a source pack at research/programs/<program-slug>/sources/<topic-slug>_resources/.
Only collect and aggregate public sources. Do not write final recommendations.
```

Academic paper collector pod:

```text
Use the academic-paper-searcher workflow.
Program: <program-slug>.
Pod: <topic>.
Search academic literature with the local paper-search MCP.
Create or update a source pack at research/programs/<program-slug>/sources/<topic-slug>_resources/.
Log title, authors, year, source, DOI or stable ID, URL, accessed date, and whether full text or only metadata/abstract was reviewed.
Do not write final recommendations.
```

Synthesizer pod:

```text
Use the research-synthesizer workflow.
Read research/programs/<program-slug>/sources/<topic-slug>_resources/source-log.md and aggregated.md.
Write a synthesis brief at research/programs/<program-slug>/synthesis/<topic-slug>.md.
Separate facts, assumptions, analysis, implications, confidence, contradictions, and open questions.
```

Critic pod:

```text
Use the research-critic workflow.
Review research/programs/<program-slug>/synthesis/<topic-slug>.md.
Write findings for evidence quality, unsupported claims, source reliability, logic gaps, risk sensitivity, and decision-readiness.
Target review path: research/programs/<program-slug>/reviews/<topic-slug>-review.md.
```

Decision-owner pod:

```text
Use the reviewed synthesis and review artifact for <topic>.
Write a decision memo at research/programs/<program-slug>/decisions/<topic-slug>-decision.md.
Do not update PRD, roadmap, sales, or implementation plans yet. State downstream updates separately.
```

## Running A Program In One Chat

Use this when you want one chat run to emulate multiple agents:

```text
Run the active program backlog as a multi-pod manual workflow.

Program: <program-slug>
Backlog: research/programs/<program-slug>/00-backlog.md
Plan: research/programs/<program-slug>/01-research-plan.md

Rules:
- Treat each backlog row as a separate pod.
- Do not merge pod outputs into one file.
- For each collector pod, create its own source pack under:
  research/programs/<program-slug>/sources/<topic-slug>_resources/
- Each source pack must include README.md, source-log.md, and aggregated.md.
- Do not write synthesis until the matching source pack exists.
- Write synthesis briefs under:
  research/programs/<program-slug>/synthesis/
- Write review artifacts under:
  research/programs/<program-slug>/reviews/
- Write decision memos only after the relevant synthesis has been reviewed.
- Do not update PRD, roadmap, sales, implementation, or archived files.
- Stop after completing the requested stage if full completion is too large for one run.
```

Useful scope modifiers:

```text
Limit this run to collector pods only. Do not synthesize, review, or decide.
```

```text
Run only P1 pods and stop after source packs plus aggregated notes.
```

## Provenance

This template was generalized from a prior research workspace. No prior project artifacts are part of the active template state.
