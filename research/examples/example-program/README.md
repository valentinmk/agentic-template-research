# Example Program: Support Quality Evaluation

> Synthetic example for template demonstration. Do not treat as evidence.

## Program Charter

**Status:** Example  
**Primary question:** How should a product team evaluate whether an AI support assistant improves support quality without increasing customer risk?  
**Decision context:** Demonstrate the source pack -> synthesis -> review -> decision workflow with one compact pod.  
**Audience:** Template users, product researchers, and agent operators.  
**Owner role:** Program owner  

## Scope

### In Scope

- Evaluation methods for support quality.
- Metrics that distinguish speed, correctness, customer satisfaction, and risk.
- Handoff shape across collector, synthesizer, critic, and decision-owner roles.

### Out Of Scope

- Real vendor selection.
- Real benchmark claims.
- Production support policy.
- Legal, privacy, or safety approval.

## Required Outputs

| Output | Location | Required before |
| --- | --- | --- |
| Source pack | `sources/evaluation-methods_resources/` | Synthesis |
| Synthesis brief | `synthesis/evaluation-methods.md` | Review |
| Review | `reviews/evaluation-methods-review.md` | Decision memo |
| Decision memo | `decisions/evaluation-methods-decision.md` | Downstream PRD or roadmap example |
| Brief | `briefs/evaluation-methods-brief.md` | Stakeholder summary example |
| Final report | `reports/evaluation-methods-report.md` | Complete handoff example |

## Open Questions

- Which quality metric should be treated as the primary success measure?
- What level of human review is required for high-risk support categories?
- Which failure modes should block launch?
