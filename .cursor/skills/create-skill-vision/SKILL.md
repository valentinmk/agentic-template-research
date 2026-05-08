---
name: create-skill-vision
description: >-
  Authors and refines Cursor Agent Skills for product-vision and research-heavy
  workspaces (e.g. strategy, market research, PRDs, regulatory briefs, roadmaps),
  using the same contract-and-eval discipline as development skills. Merges
  Cursor skill mechanics with create-dev-skill patterns. Use when creating or
  updating a project or personal skill for this repo, tightening trigger
  descriptions, converting a workflow into a reusable skill, or comparing skill
  drafts with baselines. Prefer Cursor's bundled create-skill for generic
  Cursor skill file layout and best practices when this repo's product-vision,
  research, or PM context does not matter. Do not use for one-off document edits
  when the deliverable is not a reusable skill definition.
---

# Create Skill Vision

Guide for **creating effective Agent Skills** in **Cursor** for **product vision**, **research-product**, and similar **document-first** workspaces.

It **defaults** to the same model as Cursor’s **bundled** create-skill (layout, frontmatter, concision; the copy ships with the IDE under the app’s skills directory--do not hand-edit that tree) and **embeds** the rigor of **`~/.codex/skills/create-dev-skill`** (workflow, role contract, eval loop, Codex/OpenAI alignment). **Deep analysis** of create-dev-skill lives in [`references/create-dev-skill-synthesis.md`](references/create-dev-skill-synthesis.md)--read it when designing non-trivial skills or porting to Codex.

**Large interactive or data-heavy deliverables** (rich tables, live layouts, heavy dashboards) may need a different artifact than a Markdown-only skill. Treat that as an explicit design decision: keep this skill focused on reusable `SKILL.md` workflows unless the user asks for an interactive canvas or the repo already has a supported canvas workflow to follow.

## When to apply

- **Use:** New or updated **`.cursor/skills/.../SKILL.md`**, trigger tuning, turning a repeated research/PM workflow into a skill, eval design, or “skill vs `AGENTS.md` vs `.cursor/rules`” decisions.
- **Prefer bundled create-skill instead when:** the task is only generic Cursor **SKILL.md** structure and conventions, with no need for this repo's **vision, research/PM, or document-first** layering or create-dev-skill **contract/eval** shape.
- **Skip:** Generic chat with no artifact; single document fix that should not become a reusable skill.

## Storage (Cursor)

| Location | Use |
|----------|-----|
| **Project** | `.cursor/skills/<name>/` — shared with the repo (this is the default for product-vision work here) |
| **Personal** | `~/.cursor/skills/<name>/` — all projects |

**Never** put custom skills in `~/.cursor/skills-cursor/` (reserved for Cursor-built skills).

## Frontmatter (required)

```yaml
---
name: skill-name          # max 64 chars; lowercase letters, numbers, hyphens; matches parent folder
description: >          # max 1024 chars, non-empty — critical for discovery
  ...
---
```

**Description rules** (from create-skill + create-dev-skill):

- **Third person** (injected into system context): “Processes…” not “I help you…”
- Skill `name` must match the parent directory and must not start/end with `-` or contain `--`.
- Include **WHAT** and **WHEN**; add **trigger terms** and, if needed, **negative** hints so adjacent skills do not fight for the same request.
- Richer description = better invocation; tune after the first draft.

## Vision-specific: skill vs repo layers

| Layer | Holds |
|-------|--------|
| **`AGENTS.md`** | Stable product/research **standards**, compliance disclaimers, document inventory |
| **`.cursor/rules/*.mdc`** | Session-wide nudges (e.g. always-on project context, `research/**/*.md` rules) |
| **`.cursor/skills/.../SKILL.md`** | **Repeatable procedures** with clear triggers: e.g. “sourced competitor row,” “regulatory brief section with jurisdiction + review date” |

Do **not** duplicate large blocks of `AGENTS.md` inside a skill—**link** and keep the skill focused on **workflow and decisions**.

## Workflow (merged)

### Phase 1 — Discovery

Gather:

1. **Purpose:** one primary workflow per skill (avoid catch-alls).
2. **Location:** project `.cursor/skills/` vs personal.
3. **Triggers:** user phrasings that should and should **not** invoke the skill.
4. **Domain:** what the model would not infer (target market, users, decision context, cited research norms per `AGENTS.md`).
5. **Outputs:** markdown structure, tables, sections, filenames.
6. **Examples:** 2–5 realistic user requests; if missing, provisional examples **marked** until confirmed.

If the user wants a **Codex**-packaged skill later, note **target runtime** early (see synthesis: `agents/openai.yaml`, `evals/`).

### Phase 2 — Artifact type (from create-dev-skill)

- **Skill** — “how work gets done” (most vision skills).
- **Role prompt** — “who owns this” (e.g. single-owner reviewer persona as a separate file—rare here).
- **Orchestrator** — routing across roles (only if delegation is the main value).

Prefer **multiple narrow skills** over one monolithic “product expert.”

### Phase 3 — Role contract (before drafting body)

Define: **mission**, **activation**, **inputs**, **outputs**, **boundaries** (allowed/forbidden), **quality bar**, **validation**. See [`references/create-dev-skill-synthesis.md`](references/create-dev-skill-synthesis.md) §3.

For **regulatory** or **compliance** skills, **forbidden** should include “presenting legal advice as fact” and require **jurisdiction** + **review date** where applicable (align with `AGENTS.md`).

### Phase 4 — Design output (when producing a design in chat)

Use this order (adapted from create-dev-skill **Required Response Shape**):

1. **Design anchors** — examples, constraints, success criteria  
2. **Artifact decision** — skill vs role vs orchestrator; Cursor vs optional Codex packaging  
3. **Alignment** — OpenAI/Codex points if relevant; else Cursor + `AGENTS.md` / rules split  
4. **Role contract** — table or bullets  
5. **File plan** — `SKILL.md`, optional `references/`, optional `evals/`  
6. **Trigger description** — draft frontmatter `description`  
7. **Evaluation plan** — 2–5 cases, expected behaviors, anti-goals, baseline (no-skill or previous revision), at least one **fresh** prompt  
8. **Validation** — manual checklist below  
9. **Assumptions and risks** — including false-positive triggers  

If you **only** write files, ensure the package still reflects these decisions.

### Phase 5 — Implementation

1. Create **`<location>/<skill-name>/SKILL.md`** first.  
2. Add [`references/`](references/) when catalogs or long examples would bloat the main file (one level deep from `SKILL.md`).  
3. Optional **`evals/evals.json`** for skills you will iterate (format in synthesis §6). This package includes **[`evals/evals.json`](evals/evals.json)** as a **template and self-check** for `create-skill-vision`—revise in lockstep with skill changes.  
4. Keep **SKILL.md under ~500 lines**; split the rest into references.  
5. **Scripts** only for deterministic, repeated steps.  
6. **Codex:** add `agents/openai.yaml` when UI metadata helps; default skill home is user’s Codex skills dir unless they specify otherwise (see synthesis).

### Phase 6 — Validation (manual if no tooling)

- [ ] Frontmatter parses; **description** states what + when  
- [ ] Every linked file exists  
- [ ] Layout matches the workflow (no empty `scripts/` “just in case”)  
- [ ] Contract, non-goals, handoffs explicit  
- [ ] At least one **realistic** prompt run after draft; compare to **baseline**  
- [ ] At least one **fresh** prompt not used in design  
- [ ] Trigger review: false positives/negatives vs nearby skills  
- [ ] Re-run or read **[`evals/evals.json`](evals/evals.json)** for this package after meaningful edits; update cases when behavior or triggers change  

### Phase 7 — Authoring principles (create-skill)

- **Concise:** assume a strong model; every section must earn tokens.  
- **Progressive disclosure:** essentials in `SKILL.md`; depth in `references/`.  
- **Concrete examples** where output shape matters.  
- **One concern per skill** where possible.  
- **No** time-sensitive claims without a review date or pointer to live docs.  
- **Consistent terminology** throughout.  
- **Forward slashes** in paths, not backslashes.

## Deep reference

- **Eval cases (this skill):** [`evals/evals.json`](evals/evals.json)  
- **Create-dev-skill analysis** (workflow, OpenAI/Codex checklist, source-catalog patterns, eval JSON, resource matrix, `openai.yaml` example): [`references/create-dev-skill-synthesis.md`](references/create-dev-skill-synthesis.md)

## Anti-patterns (quick)

- Vague names (`helper`, `utils`) or one skill for every possible request.  
- Duplicating `AGENTS.md` or stable repo rules inside the skill.  
- No eval, only seed examples—**overfitting** to drafting prompts.  
- Legal/compliance skills without jurisdiction, review date, and “not legal advice.”  
- Custom skills under `skills-cursor` or giant `SKILL.md` with no `references/`.

## Checklist before shipping

- [ ] Name and description follow rules; third person; triggers + optional negatives  
- [ ] Role contract and non-goals explicit  
- [ ] `AGENTS.md` / rules referenced instead of duplicated  
- [ ] References one level deep; main file lean  
- [ ] Eval plan or `evals/` for reusable skills; for this skill, align with [`evals/evals.json`](evals/evals.json) when revising  
- [ ] Fresh prompt + baseline comparison completed  
