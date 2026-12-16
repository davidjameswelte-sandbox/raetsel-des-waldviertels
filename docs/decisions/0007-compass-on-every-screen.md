# 0007. Show the compass on every screen, inside as well as outside

- **Status:** Proposed
- **Date:** 2026-12-16
- **Decided by:** David Welte
- **Supersedes:** one point of decision 0006 (inside screens have no compass)

## Context

Decision 0006 said that outside screens have compass exits and a small compass, while inside
screens use doors and have no compass. Talking through the kinds of inside screens showed a
problem: an inside place is not always a single room. A cave system, for example, is several
connected screens, and without a compass a child could easily get lost in it. Showing the compass
only outside would also make the corner of the screen change from place to place.

## Options considered

1. **Keep 0006 as it is**, and help children find their way in caves with landmarks, such as
   glowing crystals or a torch by the way out.
2. **Show the compass in caves only**, which means a third kind of screen.
3. **Show the compass on every screen**, inside and outside.

## Decision

Option 3: **the compass is shown on every screen**, inside as well as outside, and always
highlights the direction the hero is facing.

- Every exit, inside or out, has a compass direction. A door in a house, for example, leads
  "south" back outside, and a cave passage leads "east" to the next cave screen.
- Inside screens can still be drawn with doors; the door simply sits on the edge that matches its
  direction.
- Everything else in decision 0006 stays as it was.

## Reasons

- One rule for every screen keeps the design, the engine and the screen data simpler.
- The screen always looks the same, so children always know where to find the compass.
- Children cannot get lost in multi-screen inside places such as caves.
- It gives more practice with north, east, south and west.

## Consequences

- Decision 0006's status becomes "Accepted, partly superseded by 0007"; its text is not edited.
- Inside screens need compass directions for their exits in the screen data.
- A single-room house shows a compass even though there is only one way out. That is accepted
  for the sake of consistency.
