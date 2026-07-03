# Quiz Forge

A single-file, dependency-free web app that generates math practice
worksheets — built for my own tutoring students, and useful to any tutor.

Pick a topic (arithmetic, linear equations, fractions, powers, geometry),
a difficulty, and a number of questions. It generates a fresh interactive
quiz with instant feedback and a score summary, and can also be printed as
a clean worksheet.

**[Try it live](#)** — or just open `index.html`, no build step, no server,
no dependencies beyond two Google Fonts loaded over CDN.

## Why I built this

As a math tutor, I regularly need quick practice sheets for students at
different levels. Existing generators online are either paywalled or full of
ads. This is mine: instant, free, and I control exactly what topics and
difficulty curves it produces.

## Features

- 5 topics: arithmetic, first-degree equations, fractions, powers, geometry
- 3 difficulty levels per topic, each with its own generation rules (e.g.
  linear equations always resolve to an integer solution)
- Instant answer checking, tolerant of decimal commas (`3,5` == `3.5`)
- End-of-quiz score summary with a full review of right/wrong answers
- Print mode (`window.print()`) for a clean paper worksheet
- Zero dependencies, zero build step — a single `index.html`

## Tech notes

- Vanilla JS, no framework — all state lives in a single `state` object
- Each topic has its own question generator function that guarantees a
  valid, checkable answer (e.g. the linear-equation generator picks the
  solution `x` first, then derives the equation from it, so it's always
  solvable in integers)
- Generators were stress-tested for 3,000+ iterations per topic/difficulty
  combination with no invalid output (see commit history / tests)

## Roadmap

- [ ] Save results to `localStorage`-free backend for tracking student progress over time
- [ ] Add negative numbers / basic trigonometry topics
- [ ] Exportable PDF answer key separate from the student worksheet

## License

MIT — see `LICENSE`.
