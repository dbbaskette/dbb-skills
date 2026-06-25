# dbb-skills

A personal [Claude Code plugin marketplace](https://docs.claude.com/en/docs/claude-code/plugins) of skills.
Each skill is packaged as its own plugin so it can be installed independently.

## Add the marketplace

From a local clone:

```
/plugin marketplace add /Users/dbbaskette/Projects/dbb-skills
```

Or, once pushed to GitHub (`<owner>/dbb-skills`):

```
/plugin marketplace add <owner>/dbb-skills
```

## Install a skill

```
/plugin install spring-ai-agentic-patterns@dbb-skills
```

Then manage with:

```
/plugin list
/plugin enable  spring-ai-agentic-patterns@dbb-skills
/plugin disable spring-ai-agentic-patterns@dbb-skills
/plugin update  spring-ai-agentic-patterns@dbb-skills
```

Skills auto-activate when their `description` matches what you're doing — no manual step needed. You can also invoke one explicitly with its namespaced slash command, e.g. `/spring-ai-agentic-patterns:spring-ai-agentic-patterns`.

## Skills in this marketplace

| Plugin | What it covers |
|---|---|
| [`spring-ai-agentic-patterns`](plugins/spring-ai-agentic-patterns/skills/spring-ai-agentic-patterns/SKILL.md) | Choosing among Spring AI's five agentic workflow patterns (chain, parallelization, routing, orchestrator-workers, evaluator-optimizer) and matching the canonical `spring-ai-examples` class/method/record names. |
| [`tdd-bugfix`](plugins/tdd-bugfix/skills/tdd-bugfix/SKILL.md) | Test-first bug fixing: reproduce the defect with a failing test, fix the root cause, then re-run to verify — with required red/green/regression gates. |

## Repository layout

```
dbb-skills/
├── .claude-plugin/
│   └── marketplace.json              # catalog: owner + plugins[]
└── plugins/
    └── <plugin-name>/
        ├── .claude-plugin/
        │   └── plugin.json           # plugin manifest
        └── skills/
            └── <skill-name>/
                └── SKILL.md
```

## Adding a new skill

1. Create `plugins/<plugin-name>/.claude-plugin/plugin.json` (name, version, description).
2. Add `plugins/<plugin-name>/skills/<skill-name>/SKILL.md` with valid frontmatter (`name`, `description`).
3. Append an entry to the `plugins` array in `.claude-plugin/marketplace.json` (`name` + relative `source`).
4. Validate: `/plugin validate .`
5. Commit. Installed marketplaces pick up changes on `/plugin update` (bump the plugin `version` so updates deploy).
