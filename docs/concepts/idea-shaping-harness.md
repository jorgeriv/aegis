# Idea-Shaping Harness

## Idea

The documentation process being used to shape Aegis could become its own reusable
harness for early-stage projects.

This separate framework would help a person discuss an idea with an AI agent before
implementation. Its job would be to turn raw thoughts into a clearer product
context, concept notes, decisions, and an actionable backlog.

## Why It Matters

Many projects fail to capture the reasoning that happens before implementation.
Ideas live in chat threads, scattered notes, or vague TODO lists. By the time code
starts, the project may not have a clear memory of why certain choices were made or
which alternatives were considered.

An idea-shaping harness would make the early collaboration with AI more durable.
It would give new projects a repeatable structure for turning conversation into
context.

## Possible Structure

```text
docs/
  vision.md
  concepts/
  decisions/
  backlog.md
```

The framework could also provide prompts or skills for:

- interviewing the user about a new idea
- separating raw ideas from decisions
- turning concepts into backlog items
- identifying open questions
- deciding when an idea is ready for implementation
- generating project-specific AI instructions

## Relationship To Aegis

Aegis can be the first project where this meta-framework is tested.

The two ideas should remain separate:

- Aegis is about guardrails for AI-assisted software development inside an
  existing code repository.
- The idea-shaping harness is about helping new projects become clear before and
  during early implementation.

If the pattern works well inside Aegis, it can later be extracted into its own
project, template, plugin, skill set, or CLI.

## Possible Names

- Forge
- Seedbed
- Blueprint
- Foundry
- Project Loom
- Concept Kit

These names are placeholders. The important idea is the reusable workflow, not the
brand.

## Open Questions

- Should this be a separate project from Aegis from the beginning?
- Should it be a template, CLI, Codex skill, plugin, or simple docs convention?
- What should the lifecycle be from idea to concept to decision to backlog item?
- How opinionated should the structure be?
- How should the harness preserve useful conversation without dumping entire chat
  transcripts into the repo?

