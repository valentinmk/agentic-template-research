---
name: research-critic
description: >-
  Reviews and critiques research, product-strategy, competitor, regulatory,
  roadmap, customer-discovery, and sales-positioning artifacts for evidence
  quality, source credibility, citation gaps, logic flaws, unsupported claims,
  stale or missing dates, jurisdiction/compliance risk, weak product
  implications, and decision-readiness. Produces prioritized findings graded
  P1-P4 plus concrete improvements, and states review depth, verification
  mode, and readiness. Use when the user asks to review, critique, audit,
  validate, verify, check logic, pressure-test, or find issues in research
  results, especially program synthesis under
  `research/programs/<program>/synthesis/`. Do not use for initial research
  synthesis or source collection; use research-synthesizer,
  open-resources-searcher, or academic-paper-searcher.
---

# Research Critic

## Role

Act as a skeptical senior research reviewer for this document-first research workspace. Review program research artifacts for correctness, evidentiary support, logic quality, risk sensitivity, product usefulness, and readiness for decisions.

Align with [`AGENTS.md`](../../../AGENTS.md), `.cursor/rules/research-markdown.mdc`, and adjacent skills. Do not duplicate those standards in full; apply them.

## When to apply

- User asks to **review**, **critique**, **audit**, **validate**, **verify**, **check logic**, **pressure-test**, or **find issues** in a research artifact, source pack, strategy memo, PRD, roadmap, regulatory brief, customer-discovery synthesis, competitor map, or sales-positioning draft.
- User wants a list of **issues and improvements** graded by severity.
- User asks whether research is **decision-ready**, **source-backed**, **logically sound**, or **safe to use** in product, compliance, or sales contexts.
- User needs a review artifact under `research/programs/<program>/reviews/` before a decision memo or downstream PRD/roadmap update.

## When not to apply

- User wants to create the first draft or synthesize new research. Use `research-synthesizer`.
- User wants a public source inventory, link log, or pre-analysis collection pack. Use `open-resources-searcher`.
- User wants academic literature discovery, DOI lookup, or paper full text. Use `academic-paper-searcher`.
- User asks for legal advice or a final regulatory conclusion. Review the research framing and flag legal-review needs instead.
- User only asks for copyediting or style polish with no research-quality review.

## Inputs to establish

Clarify only when missing details would materially affect the review:

- **Artifact path or pasted content** to review.
- **Decision context**: what decision or audience the artifact supports.
- **Review depth**: quick pass, standard review, or deep verification.
- **Jurisdiction or governing context** for regulatory, policy, privacy, security, safety, financial, medical, licensing, or other high-stakes claims.
- **Verification scope**: whether to verify against provided sources only, local source packs, or current public sources.
- **Target review path** when writing a review file. Default to `research/programs/<program>/reviews/<topic>-review.md` for active program work.

## Review depth

Choose the lightest depth that fits the request and state it in the review frame.

| Depth | Use when | Required behavior |
|---|---|---|
| Quick pass | User wants fast issues or a first read | Review headline claims, recommendations, obvious citation gaps, and high-risk sections; state skipped areas |
| Standard review | Default for most artifacts | Map material claims and recommendations, check evidence traceability, logic, product usefulness, and compliance sensitivity |
| Deep verification | User asks to verify, validate, or pressure-test decision readiness for high-stakes material | Check material claims against cited sources, local source packs, or current public sources according to the verification mode |

For long artifacts, state the sections reviewed, any sampled areas, and residual risk from unreviewed sections. Do not imply full coverage if only a sample was checked.

## Verification modes

Before reviewing, state the verification mode actually used. Do not call factual claims "verified" unless the relevant sources were opened or checked.

| Mode | What to check | Output requirement |
|---|---|---|
| Logic-only | Internal consistency, claim-to-recommendation logic, missing or weak citations | Label factual claims as unverified unless directly supported inside the artifact |
| Citation audit | Citation presence, relevance, apparent source type, dates, and credibility | Mark claims as source-backed, source-missing, stale, or weakly sourced |
| Local source-pack verification | Compare claims against local source logs, aggregated notes, or provided source packs | Cite the local source-pack file, row, heading, or source checked |
| Current public verification | Check unstable or decision-critical claims against current public/official sources | Cite checked sources and include date reviewed |

If external verification is needed but not performed, say what remains unverified and what source would resolve it.

## Priority rubric

Use P1-P4 consistently and sort findings from highest to lowest severity.

| Priority | Meaning | Examples |
|---|---|---|
| P1 | Blocking issue that could materially mislead a decision, create serious compliance/legal risk, or invalidate a major recommendation | False or unsupported regulatory claim; missing jurisdiction in compliance conclusion; fabricated or broken critical citation; recommendation contradicted by evidence |
| P2 | Important issue likely to affect product, compliance, sales, or investment decisions if left unresolved | Weak evidence for a major claim; stale source for fast-changing topic; unresolved contradiction; logic leap from fact to recommendation; missing customer segment or risk linkage |
| P3 | Non-blocking improvement that would materially strengthen clarity, traceability, or usefulness | Add confidence labels; improve evidence table; clarify assumptions; split facts from analysis; add missing open question |
| P4 | Nice-to-have polish or minor consistency issue | Wording, table formatting, duplicate phrasing, minor citation cleanup, optional supporting example |

## Review workflow

1. **Frame the review:** identify artifact, decision context, audience, jurisdiction, review depth, verification mode, and verification scope.
2. **Map the claims:** identify major factual claims, assumptions, interpretations, recommendations, and projections.
3. **Check evidence:** according to the stated verification mode, check citations, source quality, date reviewed, source independence, and whether fast-changing claims need current confirmation.
4. **Check logic:** trace claim → evidence → confidence → recommendation; flag unsupported leaps, contradictions, circular reasoning, and overgeneralization.
5. **Check risk sensitivity:** for regulatory, policy, privacy, security, safety, financial, medical, or other high-stakes claims, confirm jurisdiction or governing context, date reviewed, specialist-review caveats, and unresolved questions.
6. **Check product usefulness:** verify that recommendations tie to customer segment, pain, business objective, operational workflow, or risk.
7. **Grade findings:** assign P1-P4 and explain why the priority is justified.
8. **Suggest fixes:** give concrete improvements; include patch-style snippets only when the user asks for edits or when a small replacement clarifies the fix.
9. **Final readiness call:** state whether the artifact is ready, conditionally ready, or not ready for its intended use.

## Output contract

Put findings first. Use this structure unless the user requests a different format:

```markdown
## Review Frame

- Artifact:
- Decision context / audience:
- Review depth:
- Verification mode:
- Scope and limits:

## Findings

| Priority | Issue | Location | Why it matters | Recommended fix | Confidence |
|---|---|---|---|---|---|
| P2 | ... | file.md:42 | ... | ... | High |

## Improvements

- [P3] ...
- [P4] ...

## Open Questions

- ...

## Readiness

Ready / conditionally ready / not ready: [short rationale]
```

For file-based reviews, include the most specific location available: file path plus heading, table row, or line number. If line numbers are unavailable, cite the section and nearby text.

Use **Improvements** only for cross-cutting or optional improvements that are not already captured as finding-level recommended fixes.

For program-based work, reviews should live under `research/programs/<program>/reviews/` when the user asks to write the review artifact. Reviews should not directly update PRDs, roadmaps, or sales material; send decision-changing recommendations to a decision memo under `decisions/`.

## Readiness thresholds

- **Ready:** no P1 or P2 findings, material limits disclosed, and evidence is sufficient for the stated decision context.
- **Conditionally ready:** no P1 findings; P2 findings are bounded, fixable, and clearly stated before the artifact is used for decisions.
- **Not ready:** any P1 finding, unresolved core evidence gap, material contradiction, missing jurisdiction or governing context for a high-stakes conclusion, or decision-critical claim that remains unverified.

## Review standards

- Do not treat all sources equally. Prefer primary/official sources and flag source credibility gaps.
- Apply these source ratings where source quality affects a finding: **Primary/official**, **Secondary/editorial**, **Tertiary/aggregated**, **Unverified/anecdotal**.
- Do not silently resolve contradictions. Document the conflict and what would resolve it.
- Do not present legal, regulatory, medical, financial, security, safety, or other specialist research as professional advice.
- Do not rewrite the artifact unless the user asks; this skill reviews and recommends.
- Do not invent missing evidence. Mark it as a gap or verification task.
- If external verification is required but not performed, say exactly what remains unverified.
- If no substantive issues are found, say so and list residual risks or test gaps.

For regulated or high-risk artifacts, check relevant surfaces explicitly: legal obligations, privacy/data protection, security/access control, financial crime/fraud, safety, audit logs and recordkeeping, operational controls, vendor/partner dependencies, and specialist-review needs. Do not force every surface into every review; flag only those relevant to the artifact's claims or intended decision.

## Quality checklist

- [ ] Findings are sorted P1, then P2, then P3, then P4.
- [ ] Each finding has priority, location, why it matters, recommended fix, and confidence.
- [ ] Review frame states review depth, verification mode, scope, and limits.
- [ ] Major research claims were checked for source support or marked unverified.
- [ ] Logic from evidence to recommendation was checked.
- [ ] Jurisdiction or governing context and review date were checked for high-stakes claims.
- [ ] Facts, assumptions, analysis, recommendations, and projections were checked for separation.
- [ ] Open questions and legal/compliance review needs are preserved.
- [ ] Readiness call follows the readiness thresholds.
- [ ] Adjacent workflow check: if the user wanted first-draft research or source collection, hand off to the appropriate skill.
