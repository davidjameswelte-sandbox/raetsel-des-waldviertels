# 0006. Screen engine: screens as data, four layers, regions and tap to walk

- **Status:** Accepted, partly superseded by 0007 (compass on every screen)
- **Date:** 2026-12-16
- **Decided by:** David Welte

## Context

The game is played screen by screen: the hero enters a screen, looks around, talks to characters,
and solves riddles that can change other screens (see the Screen engine epic). Decision 0005 fixed
the screen format at 16 by 12 tiles in 4:3. This record decides how a screen is built and how the
engine behaves, so that many screens can be added later without changing the engine.

Lessons from the "ritterin-shark" prototype:

- Each screen was a map of letters, one letter per tile. One letter had to stand for both the
  ground and whatever stood on it, so the legend grew to around fifty letters.
- Exits were written separately on both screens of a connection, so the two ends could disagree.
- Conversations were written as program code, and some story rules (such as the fallen trunk
  that clears once Jack's axe is used) were built into the walking code.
- Moving by tapping was far more fun and intuitive on a tablet than the arrow keys.
- A golden eagle that flew over now and then caused real excitement.

## Options considered

1. **Screens written as code**, as parts of the prototype were. Flexible, but every new screen
   needs programming, and story rules leak into the engine.
2. **One letter map per screen**, as in the prototype. Simple, but it mixes ground and objects and
   runs out of letters.
3. **Screens as data with separate layers**, read by a general engine.
4. **Files from an external map editor such as Tiled.** Convenient for drawing maps, but another
   tool to learn now. Left open: the data format should allow adding a converter later.

## Decision

Option 3: **every screen is described as data, and a general engine reads it.** The engine knows
nothing about the story; conditions such as "only after the bridge riddle is solved" live in the
data.

**Kinds of screen**

- A screen is either **outside** or **inside**.
- Outside screens have up to four exits, **north, east, south and west**, shown with a small
  compass, as in the prototype. Each exit has its own position along its edge, so entrances are
  not always in the middle.
- Inside screens are entered and left through **doors** and have no compass.
- Each **connection between two screens is stored once**, with both ends, so they can never
  disagree. An automated test checks that every connection is valid.

**Four layers**, drawn from the bottom up:

1. **Ground:** grass, path, field, stone, water and so on. Each tile type says, in one tile table,
   what it looks like and whether the hero can walk on it.
2. **Characters and decorations:** characters, objects, scenery and the hero. Things lower on the
   screen are drawn in front of things higher up, so the hero can pass in front of or behind a
   fence naturally.
3. **Overhead:** things the hero walks behind, such as tree crowns, roof edges or a bridge arch.
4. **Sky:** things that pass over now and then, such as an eagle, a cloud or later a dragon. The
   sky is purely visual: it never blocks a tap and never covers a riddle or conversation.

**What can be on a screen**

- **Characters**, who talk and can start riddles and events.
- **Objects**, which can be picked up. Once taken, an object stays gone in that save slot.
- **Scenery**, which is mostly silent. A few pieces say a short line when tapped, and some can
  hide a small surprise, such as a Taler under a stone.
- **Exits** and doors.

**Moving and tapping**

- **Tap to walk** is the main control: a tap on a tablet or a click with a mouse, and the hero
  finds her own way around obstacles. The arrow keys still work as a backup.
- If she taps somewhere she cannot reach, the hero walks **as close as she can**.
- Tapping a character or object makes the hero **walk up beside it first**, then the
  conversation or action starts.

**Events**

- Events can happen when the hero enters a screen or taps something. Each event can have a
  **condition** on the game's state and can be set to happen **only once**.
- An event can be an **ambush**: a creature jumps out and demands a riddle before the hero may
  pass. The hero is **never trapped**: after a wrong answer she gets another riddle or can step
  back. Ambush riddles go through the adaptive system like any other riddle.

**Regions**

- Every screen belongs to a **region**, such as the town, the scary forest or the mountains.
- Each region has its own small data file for what its screens share: **music**, **sky
  creatures** (for example eagles over the mountains, bats over the scary forest), its table of
  **random encounters** (the town may have none), and which **kinds of riddle** it favours (for
  example times tables in the mountains). How hard each riddle is still comes from the child's
  own skill level.

**State and transitions**

- What happens in the game (events seen, riddles solved, objects taken) is kept **per save slot**.
  The skill level stays with the child (see the Student onboarding epic).
- Screens change with a short **fade**.

## Reasons

- Screens as data mean a new screen is new data and art, not new code, and Claude Code can draft
  screens quickly for the owner to check.
- Keeping story rules out of the engine avoids the special cases that crept into the prototype.
- Separate layers keep the tile set small and make the world look less flat.
- Storing each connection once removes a whole class of mistakes.
- Regions make an area feel consistent and keep each screen's data short.
- Tap to walk and the sky creatures were the parts of the prototype that children enjoyed most.

## Consequences

- The engine needs path-finding, drawing in order from top to bottom, and the four layers.
- The art is needed per layer: ground tiles, objects and scenery, overhead pieces, and sky
  creatures.
- A data format for screens and regions has to be designed and checked by automated tests.
- Carrying and using items needs an inventory, which is its own epic.
- Every ambush needs a way out, and the adaptive system must supply its riddles.
