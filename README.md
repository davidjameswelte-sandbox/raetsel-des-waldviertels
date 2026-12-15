# Rätsel des Waldviertels

An adaptive maths adventure for Austrian primary school pupils in years 1 to 3. Children explore
the Waldviertel as a hero of their own choosing and solve riddles along the way. The riddles
follow the Austrian primary school curriculum (Lehrplan der Volksschule, 2023) and get easier or
harder depending on how each child is doing. Reading practice is planned for a later release.

## Status

Early setup. There is no playable game in this repository yet.

The idea was first tried out in a single-page prototype, kept separately in the
`ritterin-shark` repository. This repository is the rebuild from the ground up.

## How it is built

- **Language:** TypeScript, in the browser and on the server
  ([decision 0001](docs/decisions/0001-typescript-as-the-project-language.md)).
- **Planning:** work is planned in Jira as epics and tickets, in two-week sprints.
- **Development:** Claude Code works on each ticket on its own branch and opens a pull request.
- **Review:** every pull request runs automated tests and gets an automated review from Grok.
  The project owner reviews and approves every change before it is merged.
- **Deployment:** each merge to `main` deploys automatically to a test server.
- **Versions:** semantic versioning, starting at 0.1.0, shown in the app with the commit
  ([decision 0002](docs/decisions/0002-semantic-versioning-shown-in-the-app.md)).

## Where things live

| Folder | Contents |
| --- | --- |
| `src/` | The game and server code |
| `tests/` | Automated tests, in the same layout as `src/` |
| `docs/decisions/` | Architecture Decision Records: one numbered file per decision |
| `docs/sprint-reports/` | A short review at the end of each sprint |
| `docs/releases/` | Release notes for each version |

Accepted decision records are never edited. A change of mind gets a new record that supersedes
the old one, so the history of every decision stays readable.

## Data protection

The game is designed to store as little as possible: pseudonymous student numbers, progress and
difficulty levels, with no names. Schools keep the link between numbers and pupils. The test
server holds made-up accounts only.

## Licence

Copyright © 2026 David Welte. All rights reserved. This is not open source software.
