---
name: scala-react-functional-course
description: Design, implement, or audit functional Scala 3, React/TypeScript, and Godot projects for this software design course.
---

# Functional software design course

Apply `rules.txt` first, followed by lectures 1–6, class notes, audited samples, then web references. All project code and examples must comply. The numbered rules are grouped below by scope.

Use immutable values, pure functions, and declarative collection transforms throughout. Exclude mutable domain objects, mutable collections, reassignment, and imperative loops. Pass time, randomness, and external data into pure logic as inputs. Keep effects at the owning boundary.

- **19** Give distinct domain concepts distinct types. Model finite states with closed types and handle them exhaustively.
- **56, 59** Use clear folder names such as `utils`. Put reports, PDFs, architecture notes, and conversation histories in the designated documentation folder.

Read each reference whose scope the task touches:

- [Scala backend](references/backend-scala.md) — services, Cats Effect, messages, authentication, routing, and tables.
- [React frontend](references/frontend-react.md) — pages, state, API callers, and Tailwind.
- [Game development](references/game-development.md) — Blender, Godot, generated assets, and player progress. For backend changes also read the Scala reference.

For reviews, inspect the affected sources and manifests against the applicable rules. Run relevant project checks. Report each violation with its rule number or lecture requirement, file and line, and smallest correction. Identify any unverified behavior.
