# Startup Pressure Test Skill

A skill to brutally pressure-test startup ideas before you waste time building the wrong thing.

Works with both **Claude Code** (as a marketplace plugin) and **Codex** (manual install). Hand the agent a startup idea and it returns a compact founder-style diagnosis: verdict, scorecard, core assumption, fatal flaws, problem reality, competition, first customer moves, and a 2-week MVP direction.

## What It Does

- Finds the core assumption
- Exposes fatal flaws
- Checks if the problem is real
- Maps current behavior and real competitors
- Plans first 10 customer moves
- Defines a 2-week MVP test
- Gives a direct strong / weak / pivot verdict

## Installation

### Claude Code

Install from the marketplace (replace with the actual marketplace path once published):

```text
/plugin marketplace add MartinP7r/startup-pressure-test-skill
/plugin install startup-pressure-test
```

Or install directly from a local clone:

```bash
git clone https://github.com/MartinP7r/startup-pressure-test-skill.git
```

```text
/plugin install /absolute/path/to/startup-pressure-test-skill
```

Restart Claude Code so it picks up the skill. Claude will activate the skill automatically based on its description, or you can ask explicitly: "use the startup-pressure-test skill on this idea: ...".

### Codex

```bash
git clone https://github.com/MartinP7r/startup-pressure-test-skill.git
mkdir -p ~/.codex/skills
cp -R startup-pressure-test-skill/skills/startup-pressure-test ~/.codex/skills/startup-pressure-test
```

Restart Codex, then invoke with `$startup-pressure-test`.

## Usage

Basic pressure test:

```text
Use the startup-pressure-test skill to pressure-test this startup idea:

A tool that turns local videos into short clips with local captions for indie hackers and creators posting product demos.
```

Brutal version:

```text
Use the startup-pressure-test skill to brutally test this startup idea:

...
```

Problem validation:

```text
Use the startup-pressure-test skill to validate whether this idea solves a real problem people pay for:

...
```

Competition mapping:

```text
Use the startup-pressure-test skill to map the real competition for this idea:

...
```

First 10 customers:

```text
Use the startup-pressure-test skill to find the first 10 customers for this idea:

...
```

MVP plan:

```text
Use the startup-pressure-test skill to build a 2-week MVP plan for this idea:

...
```

Deep report:

```text
Use the startup-pressure-test skill to do a deep full report on this startup idea:

...
```

If you only invoke the skill without an idea, it will ask for the startup idea, target customer, and what the customer should do or pay for.

In Codex specifically, replace `the startup-pressure-test skill` with `$startup-pressure-test` in the prompts above.

## Modes

- `pressure-test`: core assumption, fatal flaws, direct verdict
- `problem-validation`: real pain, early adopter, validation criteria
- `competition-map`: current behavior, direct/indirect competitors, switching cost
- `first-10-customers`: manual traction plan
- `mvp-plan`: smallest 2-week MVP test
- `full`: compact all-in-one diagnosis

## Output

Default output is compact:

```text
Verdict
Scorecard
Core Assumption
Fatal Flaws
Problem Reality
Competition
First 10 Customers
MVP
```

## Repo Layout

```text
.
├── .claude-plugin/
│   └── plugin.json              # Claude Code plugin manifest
└── skills/
    └── startup-pressure-test/
        ├── SKILL.md             # Skill definition (used by both Claude and Codex)
        ├── agents/openai.yaml   # Codex-specific agent metadata (ignored by Claude)
        └── references/
            └── playbooks.md     # Mode playbooks
```

## Troubleshooting

**Claude Code** doesn't see the skill: confirm the plugin is enabled in `/plugin` and that `.claude-plugin/plugin.json` exists at the plugin root.

**Codex** doesn't recognize `$startup-pressure-test`: restart Codex after copying the skill, then verify:

```bash
ls ~/.codex/skills/startup-pressure-test
```

You should see `SKILL.md`, `agents/`, and `references/`.

## License

MIT
