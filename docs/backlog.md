# Backlog

This backlog captures implementation-shaped work that emerges from concept notes.
Items here are not commitments. They are candidates for future design and build
work.

## Candidate Features

- Create `aegis init` as the first entry point for installing Aegis into a project.
- Add an init-time project interview that combines repository inspection with user
  questions.
- Generate a project profile describing languages, frameworks, package managers,
  test commands, lint commands, and static analysis tools.
- Generate a human-readable project guide for humans and AI agents.
- Generate structured local configuration in `.aegis/aegis.json`.
- Recommend checks before installing or modifying project tooling.
- Provide check profiles for fast local hooks, manual review, and CI.
- Add a staged-diff AI review command.
- Add a doctor command that explains missing tools, broken checks, and incomplete
  configuration.

## Candidate Research Tasks

- Compare owning Git hooks directly with integrating through the `pre-commit`
  framework.
- Identify a minimum provider-neutral interface for AI review adapters.
- Explore names and formats for the human/AI project guidance file.
- Define what Aegis should infer automatically versus ask interactively.

