# Project Interview

## Idea

When Aegis is initialized inside an existing repository, it should interview the
user and inspect the project to understand the project's shape.

The interview should focus on the tooling and conventions Aegis needs in order to
install useful checks and generate useful guidance for humans and AI agents.

## Why It Matters

Aegis should not assume every project uses the same language, framework, test
runner, linter, formatter, or quality bar.

An init-time interview lets Aegis become project-aware before it installs hooks,
check profiles, prompts, or configuration. It also gives the user a chance to
confirm what should be enforced, what should only be advisory, and what should be
left alone.

## Possible Inputs

- repository files and directory structure
- package manager files
- test, lint, typecheck, and formatting commands
- CI configuration
- project language and framework choices
- code ownership or risk areas
- team style preferences
- deployment and release workflow

## Possible Outputs

- `.aegis/aegis.json` for structured configuration
- a human-readable project guide for humans and AI agents
- recommended check profiles
- recommended Git hooks
- recommended CI checks
- prompts and schemas tailored to the project
- a report explaining what was inferred, what was confirmed, and what remains
  unknown

## Project Guide

The interview should probably generate a durable project guidance file. This file
would describe project conventions in a way that is useful to both humans and AI
agents.

Possible names:

- `.aegis/project.md`
- `.aegis/guide.md`
- `.aegis/constitution.md`
- `.aegis/context.md`

The guide might include:

- project purpose
- architecture overview
- code style and naming conventions
- testing expectations
- preferred patterns
- patterns to avoid
- risky areas requiring extra review
- commands agents should run before claiming work is complete

## Open Questions

- How much should Aegis infer automatically before asking the user?
- Should the interview be interactive, non-interactive, or both?
- Should Aegis ever install missing project tooling, or only recommend it?
- What should the generated guidance file be called?
- How should users update the interview outputs as the project evolves?
- What answers should become structured config versus prose guidance?

