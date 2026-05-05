# Roadmap

Tracked improvements identified by evaluation against [Anthropic's Agent Skills best-practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) and [OpenAI's Codex skills docs](https://developers.openai.com/codex/skills). The HIGH priority items are addressed in the current shape; this file lists what remains.

## Already addressed

- **Trimmed description** to ~60 words / ~440 chars in Anthropic's natural-language style (`"...Use when the user asks for..."`) instead of the long quoted-trigger-phrase enumeration.
- **Three evaluation scenarios** under `skills/startup-pressure-test/evaluations/` covering strong, weak, and ambiguous-pivot verdicts.
- **Workflow checklist** in `SKILL.md` so Claude doesn't silently skip diagnosis sections during multi-section runs (`full`, `pressure-test`, deep mode).

## MEDIUM priority

### Add a table of contents to `references/playbooks.md`

`references/playbooks.md` is 190 lines (>100). [Anthropic's spec](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#structure-longer-reference-files-with-table-of-contents) recommends a TOC at the top of any reference file >100 lines so Claude can see the full structure even when previewing with partial reads (`head -100`).

**Action**: Add a `## Contents` section listing the five mode playbooks at the top of `references/playbooks.md`.

### Trim the `## Language` section in SKILL.md

Most of the section instructs Claude to match the user's language — Claude's default behavior, costing tokens for nothing. Anthropic's principle: *"Default assumption: Claude is already very smart. Only add context Claude doesn't already have."*

**Action**: Drop the language-matching sentence. Keep only the non-obvious rule: preserve startup terms (`ICP`, `MVP`, `PMF`, `early adopter`, `switching cost`, `wedge`) in English even when responding in another language.

### DRY the "discovery questions ask about past behavior" rule

Currently appears in three places: `SKILL.md` Rules section, `references/playbooks.md` Problem Validation section, `references/deep-mode.md` Customer Discovery section. Anthropic's *"Use consistent terminology"* principle plus DRY suggests one canonical location.

**Action**: Pick one canonical location (probably `references/playbooks.md`) and have the others reference it instead of restating it.

### Consider gerund-form name (breaking change)

[Anthropic prefers gerund form](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#naming-conventions) (`processing-pdfs`, `analyzing-spreadsheets`) over noun phrases. A rename to `pressure-testing-startups` would align — but breaks the `$startup-pressure-test` invocation in Codex for existing users.

**Action**: Skip unless the project is still pre-1.0 with no users. If renamed, update `plugin.json`, the skill directory name, the README, and all eval `query` fields.

## LOW priority

### Per-mode worked examples

`examples/full-diagnosis.md` calibrates the full-mode output. The `competition-map`, `first-10-customers`, and `mvp-plan` modes have different output shapes and would benefit from their own calibration examples.

**Action**: Add `examples/competition-map.md`, `examples/first-10-customers.md`, `examples/mvp-plan.md`. Reference them from `SKILL.md` Calibration section.

### Output template ↔ worked example sync

The empty template in `SKILL.md` `## Default Output` and the filled-in `examples/full-diagnosis.md` cover similar ground intentionally (template = shape, example = resolution). When the template changes, the example must change in lockstep.

**Action**: Either add a comment in both files reminding maintainers to sync, or write a script that asserts the example uses the same section headings as the template.

### Expand `agents/openai.yaml`

[OpenAI Codex's spec](https://developers.openai.com/codex/skills) supports `icon_small`, `icon_large`, `brand_color`, `policy.allow_implicit_invocation`, and `tool_dependencies`. Adding a brand color and an icon would polish the Codex picker UI. Not required for correctness.

**Action**: Source or commission a small SVG icon, pick a brand color hex, add to `skills/startup-pressure-test/agents/openai.yaml`.

### Multi-model evaluation

Anthropic's checklist requires testing with Haiku, Sonnet, and Opus. The three eval scenarios under `evaluations/` should be run against each tier; a rougher diagnosis from Haiku may indicate gaps in `SKILL.md` (Haiku needs more guidance than Opus).

**Action**: Run all three scenarios on each model tier, document pass/fail, and use Haiku failures to identify where SKILL.md needs more explicit guidance.

## Out of scope for this skill

These come up during evaluation but don't apply here:

- **Scripts (`scripts/`)** — the skill is purely instructional; no executable utilities are needed.
- **Assets (`assets/`)** — no templates, fonts, or images that get used in output.
- **Plan-validate-execute pattern** — this is for Skills with destructive operations (e.g. PDF form filling). Diagnoses are not destructive.
- **MCP tool references** — the skill doesn't call any MCP tools.
