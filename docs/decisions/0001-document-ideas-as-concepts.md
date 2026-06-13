# 0001. Document Ideas As Concepts Before Backlog Items

## Status

Accepted

## Context

Aegis is currently an idea sketch. Early conversations include product direction,
implementation ideas, naming questions, workflow questions, and possible future
projects.

Putting every thought directly into a backlog would make the project look more
certain than it is. Keeping everything only in conversation would make the context
too easy to lose.

## Decision

Use lightweight concept notes to capture substantial ideas before turning them into
implementation backlog items.

The project will use this structure:

```text
docs/
  vision.md
  concepts/
  decisions/
  backlog.md
```

Concept notes are exploratory. Backlog items are implementation-shaped. Decision
records preserve choices that should guide future work.

## Consequences

This gives Aegis a low-friction way to preserve product thinking without pretending
that every idea is ready to build.

It also gives us a real project in which to test a more general idea-shaping
harness that might later become a separate reusable tool.

