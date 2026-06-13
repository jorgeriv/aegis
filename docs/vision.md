# Aegis Vision

Aegis is a project-agnostic harness for AI-assisted software development.

Its purpose is to help existing software projects use AI agents without losing the
discipline of conventional engineering practice: tests, review, static analysis,
clear project conventions, and explicit quality gates.

## Product Shape

Aegis should install an operating layer around a repository. That layer should help
humans and AI agents understand how the project works, choose the right checks for
the right moment, and make changes with more confidence.

Aegis should not assume one programming language, framework, AI provider, or team
workflow. It should discover and document the local project shape, then configure
itself around that shape.

## Working Hypothesis

AI-assisted development improves when the project gives agents the same kind of
orientation a thoughtful teammate would need:

- what the project does
- how it is built, tested, linted, and deployed
- what code style and architecture patterns matter
- which areas are risky or sensitive
- what checks are advisory and what checks should block work

Aegis should make that orientation explicit, repeatable, and easy to update.

## Design Posture

- Start advisory before becoming blocking.
- Prefer executable checks over prose rules.
- Keep generated guidance readable by humans.
- Keep structured configuration readable by tools.
- Make automation removable.
- Use AI where judgment and synthesis help.
- Use deterministic tools where deterministic tools are better.

