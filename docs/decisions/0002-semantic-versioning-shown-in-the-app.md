# 0002. Semantic versioning, shown in the app

- **Status:** Accepted
- **Date:** 2026-12-15
- **Decided by:** David Welte

## Context

Every merge to the main branch deploys automatically to the test server. Friends and family will
test the game there. The owner needs to see at a glance which change is live, and the paper
trail needs releases that can be named and referred to.

## Decision

- Use **semantic versioning** (`MAJOR.MINOR.PATCH`), starting at **0.1.0**.
  - PATCH: bug fixes only.
  - MINOR: new features, such as a new screen or riddle type.
  - MAJOR: stays at 0 until the first release to schools, which becomes 1.0.0.
- The app shows the version and the **short commit hash** on screen, for example
  `v0.1.0 (a1b2c3d)`. The first "hello world" page shows them as well.
- The version lives in one place (`package.json`). The build reads it from there, and reads the
  commit hash from Git, so neither is ever typed by hand.
- Each new version gets a Git tag (`v0.1.0`) and an entry in `docs/releases/`.

## Reasons

- The commit hash shows exactly which change is deployed, even between version bumps.
- Visible version numbers make each automatic deployment easy to check, and let testers report
  which version they saw a problem in.
- Semantic versioning is the common standard, so the release history reads clearly in the
  portfolio.

## Consequences

- Whoever closes a release (the owner, or Claude Code on a ticket) bumps the version and writes
  the release notes.
- The version label must stay small and unobtrusive on the game screens so it doesn't distract
  children.
