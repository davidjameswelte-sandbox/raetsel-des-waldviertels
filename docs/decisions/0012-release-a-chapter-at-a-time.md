# 0012. Release the game a chapter at a time

- **Status:** Proposed
- **Date:** 2026-12-17
- **Decided by:** David Welte

## Context

The story has grown to a prologue and five chapters, with roughly fifty named characters (see
docs/story/story-bible.md). That is a strong selling point: fifty characters to talk to, and
every conversation is reading practice. But every character needs lines that are written, checked
for simple German and built, and the owner has four to six hours a week. Building the whole game
before anyone can play it would take a very long time.

Decision 0004 set the scope of the first release (second grade, text only, four heroes, no names),
but not how much of the story it contains.

## Options considered

1. **Release the whole game at once**, once all five chapters are built. One finished product, but
   nothing reaches children or schools for a long time, and there is no early feedback.
2. **Release a chapter at a time:** the prologue and chapter one first, then each new chapter as an
   update.
3. **Release a small slice that cuts across all chapters.** Shows the whole world early, but the
   story would be unfinished everywhere.

## Decision

Option 2.

- **The first release** contains the **prologue and chapter one**: about fifteen characters, done
  properly.
- **Each later chapter** arrives as an **update**. The story is already gated by chapter, so each
  chapter is a natural unit to build and release.
- The full cast of about fifty characters is described as the vision for the whole game when
  presenting it to schools.

## Reasons

- Children and schools can play much sooner, and early feedback shapes the later chapters.
- Each chapter is a manageable goal for four to six hours a week.
- Regular new chapters give schools a reason to keep using the game.
- The gating already in the story (Funki, the tools, the diamond key, the gate) marks where each
  chapter ends.

## Consequences

- **Versions** (decision 0002): the first release to schools is version 1.0.0; each new chapter is
  a new minor version, such as 1.1.0.
- **Saves carry over** (decision 0011): a child's save slots and skill levels continue into each
  new chapter without starting again.
- **No dead ends at the end of a released chapter:** when a child finishes the last chapter that is
  out so far, the game says that the story continues soon, and the side quests and coin riddles
  (such as the wishing well and the Goldesel) stay open, so there is always something to do.
- Each chapter needs its own characters, art and lines finished before release, and the backlog is
  planned chapter by chapter.
- The epics and tickets for the story are grouped by chapter.
