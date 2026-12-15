# 0001. TypeScript as the project language

- **Status:** Accepted
- **Date:** 2026-12-15
- **Decided by:** David Welte

## Context

Rätsel des Waldviertels is an online educational maths game for Austrian primary schools
(years 1 to 3), rebuilt from the "ritterin-shark" prototype. It needs a browser game client and a
server with a database that stores pseudonymous student numbers, progress, and a difficulty level
for each strand of the skill ladder.

The code will be written mostly by AI developers (Claude Code) and reviewed by the owner, so the
owner's review time is the main bottleneck. The owner has many years of C# experience and no
production TypeScript experience. Learning new skills is an explicit aim of the project.

## Options considered

1. **TypeScript for both the browser and the server (Node.js).** One language. Code such as the
   skill ladder definitions can be shared between client and server. TypeScript is the most
   common language for web development. It is new to the owner.
2. **TypeScript in the browser, C# (ASP.NET Core) on the server.** Plays to the owner's
   strengths, so server code (data protection, adaptive logic) is faster to review. Two
   languages and two toolchains, and shared definitions need duplicating or generating.
3. **C# throughout (Blazor in the browser).** One familiar language. Blazor is heavier to load
   and less common for browser games aimed at children.
4. **Python on the server.** Sound and widely used, but it would be a third language with no
   advantage over the options above.

## Decision

Use **TypeScript for both the browser and the server**, with the compiler's `strict` mode
switched on from the first commit.

## Reasons

- Learning TypeScript adds a valuable, widely used skill to the owner's portfolio.
- One language for the whole project means one toolchain, and the skill ladder and riddle rules
  can be shared between client and server instead of written twice.
- TypeScript was designed by the same person as C#, so the owner's C# experience carries over.

## Consequences

- **Risk:** TypeScript inherits JavaScript quirks (loose equality, `this` binding, a large
  package ecosystem) where subtle mistakes in AI-written code can hide, and the owner will be
  slower to spot them at first.
- **Mitigations:** `strict` mode in the compiler; a linter and formatter that run automatically
  on every pull request; automated tests in CI; the Grok reviewer flagging risky changes; and few,
  carefully chosen dependencies.
- **Workload:** learning a new language, the Jira pipeline and the AI tooling at the same time is
  a lot for 4 to 6 hours a week. If review becomes the bottleneck, revisit option 2 (a C# server)
  in a new decision record.
