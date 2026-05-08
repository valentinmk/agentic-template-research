# AGENTS.md

## Project Context

This is a reusable research and product-development workspace template.

It is designed to seed new document-first projects where teams need to collect evidence, synthesize findings, critique research quality, make decisions, and only then produce downstream artifacts such as PRDs, roadmaps, positioning, strategy memos, or operating plans.

This is not primarily a software-development project. Treat Markdown documents and research artifacts as the main deliverables unless the seeded project explicitly adds code.

Each new project should define its domain, customers, stakeholders, constraints, and evidence standards in the project profile below before running active research programs.

## Project Profile

Replace this section when seeding a new project.

- Project / product area:
- Primary research objective:
- Target customers / users:
- Relevant buyers and stakeholders:
- Key workflows or jobs to be done:
- Key product, market, regulatory, operational, or technical topics:
- Jurisdictions or markets in scope:
- Known constraints:
- Out of scope:

## Working Style

- Treat documents as the main project artifacts.
- Prefer clear, decision-oriented writing over broad essays.
- Separate facts, assumptions, analysis, and recommendations.
- Convert research findings into product, strategy, operational, or go-to-market implications whenever possible.
- Track open questions explicitly.
- Use concise Markdown with tables where comparison or prioritization is useful.
- Keep active files organized under `/research` unless another folder is clearly more appropriate.
- Use `research/programs/<program>/` as the default home for active work.
- Keep source collection, synthesis, review, and decisions as separate artifacts.
- Treat archived files as prior evidence, not the active project structure.

## Research Standards

- Use current, credible sources for market, competitor, regulatory, pricing, product, technical, and customer claims.
- Prefer primary sources when possible:
  - Regulator, government, or standards-body publications
  - Company product pages and documentation
  - Official filings, registers, procurement documents, or public datasets
  - Public customer case studies
  - Peer-reviewed papers, preprints, and academic databases when scholarly evidence is relevant
  - Technical documentation, audits, specifications, or changelogs
- Clearly cite sources with links.
- Include the date of review for regulatory, pricing, competitor, market, or otherwise fast-changing information.
- Mark confidence levels for conclusions when evidence is incomplete.
- Avoid presenting assumptions as facts.
- For program work, record whether evidence came from source packs, synthesis briefs, reviews, or decision memos.
- Use the local `paper-search` MCP server for academic literature discovery when a program needs scholarly sources, papers, DOI lookup, or open-access full text.

## Product Management Standards

- Tie every product recommendation to a customer segment, user pain, job to be done, business objective, risk, or strategic constraint.
- Define target users, workflows, acceptance criteria, success metrics, dependencies, and non-goals when writing product artifacts.
- Make scope boundaries explicit with "in scope" and "out of scope" sections.
- For MVP work, prioritize the smallest credible product increment that can demonstrate the core customer value and risk controls for the domain.
- Do not start MVP, PRD, roadmap, or sales-positioning updates until the relevant program has reviewed synthesis or a decision memo.
- Highlight dependencies across legal, compliance, security, operations, support, partnerships, data, infrastructure, and finance where relevant.

## Compliance and Risk Standards

- Regulatory, legal, security, privacy, safety, financial, medical, or other high-stakes guidance must be treated as research support, not professional advice.
- Always identify jurisdiction or governing context when discussing licensing, compliance, statutory obligations, policy obligations, or regulated workflows.
- Call out unresolved specialist-review questions.
- Pay special attention to domain-specific risk surfaces such as:
  - Legal and regulatory obligations
  - Privacy, data protection, and retention
  - Security, access control, and auditability
  - Fraud, abuse, financial crime, or safety risks
  - Operational controls and recordkeeping
  - Vendor, partner, and infrastructure dependencies
  - Customer harm, reputational risk, and support burden

## Research Operating Model

Active work lives under `/research/programs/<program>/`.

Each program should use this structure:

- `README.md` — program charter and scope
- `00-backlog.md` — research questions and pod queue
- `01-research-plan.md` — pod sequencing, handoff rules, and acceptance gates
- `sources/` — source packs created by collector agents
- `synthesis/` — decision-oriented briefs created from source packs
- `reviews/` — critic reviews of synthesis and decision-readiness
- `decisions/` — decision memos authorizing downstream product work

Reusable templates live under `/research/templates/`.

The end-to-end research workflow is documented in `/research/WORKFLOW.md`.

Archived prior work lives under `/research/archive/`. Do not edit archived content unless the user explicitly asks to correct the historical record.

Synthetic examples live under `/research/examples/`. Do not treat examples as evidence, active research, or product direction.

## Agentic Workflow

- **Collector pods** create source packs only. They should not write final recommendations.
- **Synthesizer pods** turn source packs into briefs with facts, assumptions, analysis, implications, confidence, contradictions, and limits.
- **Critic pods** review evidence quality, logic, source gaps, risk sensitivity, and decision-readiness.
- **Decision-owner pods** write decision memos after review. PRDs, roadmaps, sales positioning, and implementation plans should cite the relevant decision memo.
- Parallel pods may run at the same time when each has a distinct source pack or synthesis target.

## Editing Conventions

- Use Markdown for research and product artifacts.
- Keep headings descriptive and scannable.
- Use tables for competitor maps, feature prioritization, risk registers, persona matrices, roadmap summaries, evidence ledgers, and decision comparisons.
- Do not remove open questions unless they are answered, moved, explicitly deprioritized, or replaced by a clearer question.
- Do not overwrite user-authored content without preserving the substance.
- Prefer using `/research/templates/` and program-local folders over creating duplicate top-level files.
- Do not remove open questions from backlogs or reviews unless they are answered, moved, or explicitly deprioritized.

## Suggested Deliverable Types

- Research briefs
- Source packs
- Competitor or alternative maps
- Product requirement documents
- Customer personas
- Jobs-to-be-done analysis
- Regulatory, policy, or risk summaries
- Risk registers
- Product roadmaps
- MVP scope documents
- Sales and positioning outlines
- Executive summaries
- Decision memos
