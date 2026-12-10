# Building Lean Software

An agent skill that makes a coding agent build **lean** software: the simplest correct design with the fewest moving parts, dependencies, and abstractions.

## What the skill does

The agent loads the skill when it designs, plans, implements, or reviews code, or when it adds a dependency. The skill gives the agent five steps. Each step has a completion condition.

1. Define the behavior as acceptance criteria (BDD).
2. Find what the standard library, the framework, and the project already give.
3. Select the simplest design.
4. Implement the change with red-green-refactor (TDD) where it is practical.
5. Review the change against a Definition of Done.

The skill also gives reference rules for KISS, YAGNI, DRY, dependencies, and tests. Read the full skill in [SKILL.md](skills/building-lean-software/SKILL.md).

## Install

Install the skill with the [`skills` CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add martinbeentjes/building-lean-software
```

This command reads the default branch (`main`). Until the skill is on `main`, install it from the `martinbeentjes-agent-skills-setup` branch:

```sh
npx skills add martinbeentjes/building-lean-software#martinbeentjes-agent-skills-setup
```

Useful options:

- `--list` shows the skills in the repository and does not install them.
- `-a <agent>` installs the skill for one agent, for example `-a github-copilot` or `-a claude-code`.
- `-g` installs the skill for your user instead of the current project.

## Repository layout

- `skills/building-lean-software/`: the skill. The CLI installs only this folder.
- `AGENTS.md` and `docs/agents/`: instructions for agents that work on this repository.

## License

[MIT](LICENSE)