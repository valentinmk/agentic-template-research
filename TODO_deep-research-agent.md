# Deep Research Agent Validation TODO

Use this checklist when the generic research agent skills are changed or when a seeded project adds domain-specific variants.

## Scope

- [ ] Validate `.cursor/skills/research-synthesizer/SKILL.md`.
- [ ] Validate `.cursor/skills/research-synthesizer/evals/evals.json`.
- [ ] Validate `.cursor/skills/academic-paper-searcher/SKILL.md`.
- [ ] Validate `.cursor/skills/academic-paper-searcher/evals/evals.json`.
- [ ] Confirm adjacent routing with `open-resources-searcher`, `academic-paper-searcher`, and `research-critic`.
- [ ] Confirm `AGENTS.md` contains the seeded project's domain profile and evidence standards.

## Review Questions

- [ ] Does the synthesizer decompose research questions before writing?
- [ ] Does it prefer source packs before adding new sources?
- [ ] Does it rate source reliability for material claims?
- [ ] Does it separate facts, assumptions, analysis, implications, recommendations, and open questions?
- [ ] Does it handle contradictions, provenance gaps, and source incentives?
- [ ] Does it include confidence labels with consistent meaning?
- [ ] Does it avoid professional-advice framing for regulated or high-stakes topics?
- [ ] Does academic literature search use `paper-search` MCP and distinguish peer-reviewed, preprint, proceedings, and metadata-only sources?
- [ ] Do paper-heavy source packs log DOI or stable IDs where available?
- [ ] Do mixed web + academic collection tasks preserve source-type boundaries?
- [ ] Do evals include happy paths, near misses, contradiction handling, and high-stakes review-date behavior?

## Validation Commands

```text
node -e "for (const f of ['.cursor/skills/open-resources-searcher/evals/evals.json','.cursor/skills/academic-paper-searcher/evals/evals.json','.cursor/skills/research-synthesizer/evals/evals.json','.cursor/skills/research-critic/evals/evals.json','.cursor/skills/create-skill-vision/evals/evals.json']) JSON.parse(require('fs').readFileSync(f,'utf8')); console.log('json ok')"
node -e "for (const f of ['.cursor/skills/open-resources-searcher/evals/evals.json','.cursor/skills/research-synthesizer/evals/evals.json','.cursor/skills/research-critic/evals/evals.json','.cursor/skills/create-skill-vision/evals/evals.json']) JSON.parse(require('fs').readFileSync(f,'utf8')); console.log('json ok')"
rg -n "<old-skill-name>|<old-domain-term-1>|<old-domain-term-2>" AGENTS.md README.md research/README.md research/templates .cursor/rules .cursor/skills TODO_deep-research-agent.md
```

## Notes

- Domain-specific seeded projects may intentionally add domain terms back into `AGENTS.md`, program files, source packs, and domain-specific skills.
- Keep the reusable template layer generic unless a file is clearly marked as example, archive, or imported prior work.
