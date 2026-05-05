# Evaluations

These scenarios test whether the skill produces accurate, calibrated diagnoses across the verdict spectrum. Use them as regression tests when modifying `SKILL.md`, `references/`, or `examples/`.

## Format

Each scenario is a JSON file matching [Anthropic's Agent Skills evaluation format](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#build-evaluations-first):

```json
{
  "skills": ["startup-pressure-test"],
  "query": "user prompt invoking the skill",
  "expected_behavior": [
    "specific behaviors the diagnosis must exhibit",
    "..."
  ]
}
```

There is no built-in runner. Run each scenario manually in Claude Code or Codex and verify the output against the `expected_behavior` list. A scenario passes only if every expected behavior is present in the diagnosis.

## Scenarios

| File | Profile | Expected verdict |
|---|---|---|
| `strong-idea.json` | Real pain + clear buyer + founder advantage + redirectable spend | Strong (possibly with one caveat) |
| `weak-idea.json` | Vitamin not painkiller + crowded category + no urgency | Weak |
| `ambiguous-idea.json` | Real pain but crowded space + founder advantage | Pivot required |

## When to add scenarios

Add a new scenario whenever:

- A real-world prompt produces a wrong verdict (regression).
- A new mode ships (one calibration scenario per mode).
- A subtle failure mode is discovered that the existing three don't cover (e.g. unknown founder background, missing pricing, B2B vs B2C ambiguity).

## What "passes" means

A scenario passes when **every** item in `expected_behavior` is plainly present in the produced diagnosis. Partial coverage = failure. Use the failures to refine `SKILL.md` rules or `references/playbooks.md`, then re-run.
