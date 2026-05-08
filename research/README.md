# Research Operating System

This folder is organized around research programs, not a fixed sequence of product documents.

The goal is to let humans or agents run parallel research pods, produce traceable source packs, synthesize findings, review evidence quality, and only then create downstream PRDs, roadmaps, sales material, strategy memos, or implementation plans.

For the complete end-to-end process, including a workflow diagram and instructions for producing briefs and final reports, see [WORKFLOW.md](WORKFLOW.md).

## Folder Model

```text
research/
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
  examples/
  archive/
```

Each program owns its backlog, source packs, synthesized analysis, review notes, and decision memos.

## Active Programs

Create active programs under [programs/](programs/). See [programs/README.md](programs/README.md) for the expected folder structure and starter templates.

## Agent Workflow

| Stage | Owner role | Output location | Purpose |
| --- | --- | --- | --- |
| Backlog and planning | Program owner | `programs/<program>/00-backlog.md`, `01-research-plan.md` | Define research questions, pod boundaries, acceptance gates, and dependencies |
| Source collection | Collector pod | `programs/<program>/sources/<topic>_resources/` | Gather public sources, log URLs, record coverage, and prepare notes |
| Synthesis | Synthesizer pod | `programs/<program>/synthesis/` | Convert source packs into decision-oriented research briefs |
| Critique | Critic pod | `programs/<program>/reviews/` | Review evidence quality, logic, unsupported claims, and readiness |
| Decision handoff | Decision owner | `programs/<program>/decisions/` | Make or document decisions after synthesis and review |

## Working Rules

- Do not start PRD, roadmap, sales, strategy, or implementation work until the relevant program has source packs, synthesis, and review.
- Keep source collection separate from synthesis. A source pack is not a final research conclusion.
- Preserve open questions until answered, explicitly deprioritized, or moved into a later backlog item.
- For current, regulatory, pricing, competitor, market, technical, or product claims, cite sources and include date reviewed where relevant.
- Mark source reliability, confidence, and unresolved contradictions for material conclusions.
- Treat regulated, high-stakes, or specialist material as research support, not professional advice.

## Templates

Use [templates/](templates/) for new projects, programs, and agent handoffs:

- [project-charter.md](templates/project-charter.md)
- [program-readme.md](templates/program-readme.md)
- [program-backlog.md](templates/program-backlog.md)
- [research-plan.md](templates/research-plan.md)
- [research-pod-brief.md](templates/research-pod-brief.md)
- [source-pack-readme.md](templates/source-pack-readme.md)
- [synthesis-brief.md](templates/synthesis-brief.md)
- [critic-review.md](templates/critic-review.md)
- [decision-memo.md](templates/decision-memo.md)
- [brief.md](templates/brief.md)
- [final-report.md](templates/final-report.md)
- [mvp-implication-map.md](templates/mvp-implication-map.md)

## Examples

Use [examples/](examples/) to inspect synthetic workflow demonstrations. Examples are not evidence and are not active programs.

## Archive

Prior linear research artifacts or imported seed evidence belong under [archive/](archive/). Treat archived content as prior evidence, not as the active project structure.
