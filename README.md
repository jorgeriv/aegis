# Aegis

Aegis is a project-agnostic harness for AI-assisted software development.

It installs practical automation around an existing repository: hooks, manual checks, review
workflows, static analysis orchestration, quality gates, and agent prompts that help teams build
faster without losing engineering discipline.

OpenAI Codex is the default first integration, but Aegis should stay provider-neutral wherever
possible. The core idea is not "use one AI tool." The core idea is to give any software project a
repeatable operating layer for working with AI and traditional development checks together.

## Goals

- Improve code quality with lightweight automated review loops.
- Make AI-assisted development faster, safer, and easier to repeat.
- Combine proven static analysis, tests, linters, and formatters with AI review.
- Help projects choose the right checks for the right moment.
- Keep automation understandable, configurable, and easy to remove.
- Work across many project types without assuming a specific framework.

## Non-Goals

- Aegis is not a project memory framework.
- Aegis is not a planning system.
- Aegis is not a replacement for tests, CI, code review, or human judgment.
- Aegis should not require every project to adopt the same toolchain.
- Aegis should not auto-edit source code from Git hooks by default.

## Early Concept

Aegis should eventually provide an installable CLI:

```bash
aegis init
aegis hooks install
aegis review staged
aegis checks run
aegis doctor
```

The first useful version might install:

- a staged-diff AI review pre-commit hook
- optional pre-push checks
- review prompts and result schemas
- static-analysis check presets
- project-local configuration
- manual commands for deeper reviews and branch handoffs

## Possible Repository Shape

```text
.aegis/
  aegis.json
  hooks/
  prompts/
  schemas/
  reports/
```

Project-local Git hooks or CI workflows can call into Aegis, while Aegis keeps its own managed
assets under `.aegis/`.

## Automation Ideas

Fast local gates:

- Review staged changes before commit.
- Block commits only for high-confidence severe findings.
- Detect likely secrets or sensitive data.
- Warn when risky files change without related tests.
- Flag migrations, auth, billing, deployment, or API-contract changes for extra review.

Manual or slower checks:

- Generate a branch handoff brief.
- Generate a pull request summary.
- Run a deeper architectural review.
- Ask an AI agent to classify test coverage risk.
- Compare changes against project conventions.
- Suggest documentation updates when behavior changes.

CI checks:

- Run Aegis review on pull request diffs.
- Validate Aegis configuration.
- Publish review summaries as artifacts or comments.
- Keep advisory checks separate from blocking checks.

## Design Principles

- Prefer executable checks over prose rules.
- Prefer advisory automation before blocking automation.
- Keep hooks fast enough that developers do not bypass them.
- Make blocking criteria explicit and configurable.
- Use AI where judgment, synthesis, or pattern recognition helps.
- Use deterministic tools where deterministic tools are better.
- Keep provider integrations swappable.
- Store prompts, schemas, and reports as plain files.

## Open Questions

- Should Aegis use its own Git hooks directly, or integrate with the `pre-commit` framework?
- What should the default profile include?
- Should severe AI review findings block commits by default?
- How should Aegis discover project language, framework, and test commands?
- What is the minimum provider-neutral adapter interface?
- Should CI integration be part of the first version or a later milestone?

## Status

This project is currently an idea sketch. No functional implementation exists yet.

## Project Notes

Early product thinking is captured under `docs/`:

- `docs/vision.md` describes the current product direction.
- `docs/concepts/` captures exploratory ideas before they become implementation
  work.
- `docs/backlog.md` tracks candidate implementation and research items.
- `docs/decisions/` records decisions that should guide future work.
