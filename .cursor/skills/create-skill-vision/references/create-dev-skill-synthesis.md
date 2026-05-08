# Create-dev-skill: synthesis and analysis

Canonical package: `~/.codex/skills/create-dev-skill` (read `SKILL.md` and `references/` when updating this synthesis).

This document is the **embedded analysis** of that skill for `create-skill-vision`. It is a condensed, portable mirror—not a license to ignore the live upstream when behavior or platform docs change.

---

## 1. Core thesis (from `create-dev-skill/SKILL.md`)

- A strong skill is **not** a vague persona. It is a **draft with**:
  - a clear **trigger surface** (when to load it),
  - an explicit **artifact contract** (inputs, outputs, boundaries),
  - a **lightweight evaluation loop** so revisions are checked, not argued by taste.
- **Adapt** open-source role examples to the **target runtime**; do not copy “expert” flavor text without boundaries.
- **Separate** skill vs **role prompt** vs **orchestrator**; do not collapse everything into one file.

**Decision rule (verbatim logic):**

| User need | Artifact |
|-----------|----------|
| “How should work get done?” | **Skill** (repeatable workflow) |
| “Who owns this kind of work?” | **Role prompt** (responsibility boundary) |
| “Who routes work across roles?” | **Orchestrator** (delegation, sequencing) |

Examples: `task analysis`, `Rust test design` → skills; `system architect` → role; `spec orchestrator` → orchestrator.

---

## 2. Eleven-step workflow (compressed)

1. Collect examples, constraints, success criteria.  
2. Identify **target runtime** and **artifact** (here: often Cursor; optionally Codex).  
3. Choose skill vs role vs orchestrator.  
4. Pick closest exemplars (see **§5** in this file).  
5. Interview: edge cases, I/O shape, tools/approvals.  
6. Align with OpenAI/Codex **when** the skill targets that stack (see **§4**).  
7. **Define the role contract before prose** (see **§3**).  
8. **Plan eval** before “done” (see **§6**).  
9. **Scaffold** deterministically (Cursor: `SKILL.md` first; Codex: may add `agents/openai.yaml`, `evals/`).  
10. Draft with explicit boundaries and outputs.  
11. **Validate** vs baseline; **tighten** triggers with realistic usage.

**Gather inputs (minimum):** 2–5 example user requests that should trigger; target path; expected outputs; local conventions; tool constraints. If examples are missing, use **provisional** examples and do not bake unconfirmed guesses into the **description** unless labeled.

**Tooling discovery:** use helpers only if you can name the **exact** path; one quick pass, then **manual** workflow—do not block on speculative tools.

---

## 3. Role contract (mandatory fields)

Before writing the body of a skill, pin:

| Field | Question answered |
|-------|---------------------|
| Mission | Single responsibility |
| Activation | Which requests should trigger it |
| Inputs | Artifacts the agent receives |
| Outputs | Artifacts it must produce |
| Boundaries | Allowed / forbidden; when to hand off |
| Quality bar | What “done” means |
| Validation | Checks or evidence before closing |

Weak prompts: “be an expert.” Strong prompts: **boundaries, artifacts, handoffs** (matches quality patterns in public role repos—see **§5**).

---

## 4. OpenAI / Codex alignment

Local summary of the upstream `create-dev-skill` OpenAI/Codex alignment guidance. The original upstream reference file is `~/.codex/skills/create-dev-skill/references/openai-codex-best-practices.md`; this package only vendors the condensed guidance below.

**Primary sources to re-check when stakes are high or behavior may have changed:**

- <https://openai.com/business/guides-and-resources/how-openai-uses-codex/>
- <https://developers.openai.com/api/docs/guides/prompting>
- <https://developers.openai.com/api/docs/guides/prompt-optimizer>

**Carry into any Codex-oriented skill:**

- **Small scope** per unit of work; one workflow per skill; explicit non-goals.  
- **Structure prompts like issues**: paths, components, snippets—not abstract persona only.  
- **Persistent repo context** in `AGENTS.md` or project rules, **not** repeated inside every generated skill.  
- **Stable** instructions in `SKILL.md`; **examples/catalogs** in `references/`.  
- **Version and evaluate**; small eval set + at least one **fresh** prompt before sign-off.  
- **Environment**: note tools, env, permissions when they change outcomes.

**Checklist (before finalizing a Codex skill):** narrow trigger; concrete example requests; stable vs task-specific split; points to `AGENTS.md`/rules; outputs + boundaries + validation; eval + fresh check; right baseline; forward-test if important.

**Cursor mapping:** same separation—**`AGENTS.md` / `.cursor/rules`** for persistent product/research context; **skill** for repeatable procedure (e.g. “how to draft a sourced competitor row”).

---

## 5. Source catalog patterns

Local summary of the upstream `create-dev-skill` source-catalog guidance. The original upstream reference file is `~/.codex/skills/create-dev-skill/references/dev-role-sources.md`; this package only vendors the condensed guidance below.

Not every role becomes a skill. The catalog justifies **names**, **boundaries**, and **handoff patterns**.

**Reusable patterns (not an exhaustive list):**

- **Orchestration:** `architect → implement → test → review` (e.g. lst97 sub-agents).  
- **Explicit ALLOWED / FORBIDDEN** and handoff when scope crosses (e.g. Toskysun).  
- **Spec pipeline:** each phase has **input and output artifacts** (e.g. zhsama).  
- **Anthropic `skill-creator`:** interview → draft → eval → compare → refine; compare to **no-skill** or **previous revision**; treat description tuning as its own pass.

**Role families (candidate only):** discovery (analyst, researcher, planner); design (architect, API); delivery (implementer, DevOps); quality (reviewer, tester, validator); maintenance (debugger, refactor); coordination (orchestrator).

**Weak pattern to avoid:** generic expert language without deliverables or stop conditions.

---

## 6. Evaluation

Local summary of the upstream `create-dev-skill` eval-artifact guidance. The original upstream reference file is `~/.codex/skills/create-dev-skill/references/skill-eval-artifacts.md`; this package only vendors the condensed guidance below.

**Minimal loop:**

1. 2–5 realistic prompts.  
2. For each: **expected behaviors** and **anti-goals**.  
3. Run draft against baseline (**no skill** for new; **previous revision** for edits).  
4. Pass / partial / fail + **evidence**.  
5. At least one **fresh** prompt not in the design set.

**Suggested layout (Codex-oriented packages):**

```text
skill-name/
├── SKILL.md
├── evals/
│   ├── evals.json
│   └── review-notes.md   # optional
└── references/
```

**`evals.json` shape (conceptual):** `skill_name`, `revision`, `cases[]` with `id`, `prompt`, `expected_behaviors[]`, `anti_goals[]`, `notes`.

**Good cases:** real user phrasing; test scope and quality; at least one **near-miss** that should *not* trigger; stable enough to reuse.

**Avoid:** only seed-wording cases; vague “quality”; changing skill + eval set together without a changelog; success after seed prompts only.

**Cursor / vision workflow:** if no `evals.json`, still run a **manual** 2–5 prompt list + one fresh check before calling the skill “stable.”

**Example in this repo:** `create-skill-vision` ships [`../evals/evals.json`](../evals/evals.json) as a working eval set and self-check; update revision and cases when the skill’s triggers or contract change.

---

## 7. Resource decision matrix (from `create-dev-skill`)

| Add | When |
|-----|------|
| `references/` | Large catalogs, variants, or context that would bloat `SKILL.md` |
| `scripts/` | Deterministic gen/validate/grade/packaging |
| `assets/` | Templates to copy or render |
| `agents/openai.yaml` | **Codex** UI metadata (name, short description, default prompt) |
| `evals/` | Forward testing, revision comparison, trigger tuning over time |

For **Cursor-only** project skills, `agents/openai.yaml` is optional; evals can live as markdown checklists in `references/` if JSON is overkill.

---

## 8. Required response shape (dev skill: prose deliverable)

When asked to **design** a dev skill in chat, `create-dev-skill` expects output in order:

1. Design anchors  
2. Artifact decision  
3. OpenAI/Codex alignment  
4. Role contract  
5. File plan  
6. Trigger description  
7. Evaluation plan  
8. Validation  
9. Assumptions and risks  

`create-skill-vision` uses the same **order**, adapted: see main `SKILL.md` “Design output” for vision/product variants.

---

## 9. Prompt design rules (condensed)

- Reread **triggers** after first draft: phrasings, false positives, passive/broad description.  
- **Narrow** responsibility; state **non-goals**; separate analysis from implementation.  
- **Concrete deliverables** where relevant (`tasks.md`, review findings, etc.).  
- **Escalation / handoff** when out of scope.  
- **Evidence-based** review criteria, not “high quality” alone.  
- **Rich** `description` in frontmatter (invocation driver).  
- **Negative** triggers when adjacent skills could compete.  
- **Stable** instructions; per-task paths/examples **outside** the skill when possible.  
- **Long** catalogs in `references/`, not in `SKILL.md`.  
- **Do not** conclude from seed prompts only—if it only works for the design examples, it is not done.

---

## 10. `agents/openai.yaml` (Codex)

The upstream `create-dev-skill` includes:

```yaml
interface:
  display_name: "Create Dev Skill"
  short_description: "Create, refine, and validate dev skills"
  default_prompt: "Use $create-dev-skill to design, refine, or evaluate a development-oriented skill, role prompt, or orchestrator for this repo or team."
```

Use the same **idea** for vision-specific Codex skills: `display_name`, `short_description`, `default_prompt` that reference the skill name.

---

## 11. How this maps to “vision” / this repo

- **Product vision** work produces **markdown research and PM artifacts** under `research/`, not application code. Skills here often encode **workflows** (e.g. sourced competitor update, PRD section, compliance brief) with the same **contract + eval** discipline as dev skills.  
- **AGENTS.md** already holds product/compliance **standards**; skills should **not** duplicate it—**reference** it.  
- **`.cursor/rules`** nudge the agent in every session; **skills** are **opt-in** via description/triggers for specialized procedures.

When the user asks for a “vision” or **research/PM** skill, still use **outputs**, **boundaries**, and **2–5 eval prompts** with **anti-goals** (e.g. “must not give legal advice as fact” for regulatory templates).
