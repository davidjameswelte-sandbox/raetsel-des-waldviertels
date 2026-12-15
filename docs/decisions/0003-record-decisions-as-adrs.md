# 0003. Record decisions as Architecture Decision Records

- **Status:** Accepted
- **Date:** 2026-12-15
- **Decided by:** David Welte

## Context

A main aim of this project is a complete, readable paper trail of every decision, so the project
can serve as an example of the owner's work. Decisions also need to be easy for the owner, for
AI developers and for any later reader to find and understand. Decisions 0001 and 0002 were
written before the format was formally chosen; they already follow it.

## Options considered

1. **Architecture Decision Records (ADRs)**, as described by Michael Nygard: one short,
   numbered Markdown file per decision, kept in the repository next to the code.
2. **A wiki or Confluence pages.** Easy to edit, but kept apart from the code, and pages tend to
   be rewritten, so the history of a decision gets lost.
3. **Notes in Jira tickets only.** Decisions get buried among tickets and are hard to find
   later.

## Decision

Record every significant decision as an ADR in `docs/decisions/`.

- One file per decision, named `NNNN-short-title.md` and numbered in the order the decisions
  were made.
- Each record has a status, a date, who decided, the context, the options considered, the
  decision, the reasons and the consequences.
- Status is one of: Proposed, Accepted, or Superseded by NNNN.
- **Once accepted, a record is never edited** apart from changing its status to "Superseded by
  NNNN". A change of mind is a new record that names the one it replaces.
- Records stay in chronological order, even where a convention would put this decision first.

## Reasons

- ADRs are a widely recognised standard, so the trail reads clearly to employers and reviewers.
- Keeping them in Git versions them alongside the code and shows when each one was added.
- Never editing accepted records keeps an honest history of how and why the project changed.
- Short files with a fixed structure keep the paperwork quick, which matters with 4 to 6 hours
  a week.

## Consequences

- Each significant choice (stack, database, hosting, data protection, adaptive logic) needs a
  short record before or alongside the work it affects.
- Claude may draft records, but the owner accepts each one.
- Small, easily reversed choices do not need a record, to keep the paperwork light.
