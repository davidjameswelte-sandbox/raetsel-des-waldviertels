# 0005. Screen format: a 16 by 12 grid in 4:3, tablet and laptop first

- **Status:** Accepted
- **Date:** 2026-12-16
- **Decided by:** David Welte

## Context

The game is seen from above, and each screen is a grid of tiles that the hero walks across. The
size and shape of that grid affects the art, how big things are to tap, and which devices the
game works well on.

- The "ritterin-shark" prototype used a grid of 16 by 12 tiles, each 48 pixels (768 by 576
  pixels in all). It worked well on a tablet and on a computer.
- 16 by 12 is exactly 4:3. iPads are 4:3 or very close to it. Android tablets and most laptops
  are wider, usually 16:10 or 16:9.
- It is not yet known which devices Austrian primary schools mostly use. This needs asking at a
  few Volksschulen as part of market research.
- On a phone held sideways, a 16 by 12 grid would make each tile about 30 pixels, which is too
  small for young children to tap reliably.

## Options considered

1. **Keep the 16 by 12 grid (4:3)**, scaled to fit the screen, with side bars on wider screens.
2. **A wider grid (16:9 or 16:10)**, which fills laptops but leaves bars above and below on
   iPads, and needs every screen to be redesigned from the prototype.
3. **A layout that changes shape with the device**, which fills every screen but makes screen
   design and testing much harder.
4. **Design for phones first**, with fewer, larger tiles per screen, which would mean more screens
   and more walking for the same world.

## Decision

- Every screen is a grid of **16 by 12 tiles**, in a **4:3** format.
- The game **scales to fit** the device, keeping its shape. On wider screens, the space at the
  sides is filled with a designed border, which can hold things like the compass and the Taler
  count, so it never looks like a mistake.
- The game is designed and tested for **tablets and laptops first**.
- **Phones are a later concern.** If they are needed, a camera that follows the hero and shows
  only part of the screen would make tiles big enough, without changing the screens themselves.

## Reasons

- The grid is proven in the prototype and fits 4:3 tablets exactly.
- Schools, the first market, mostly use tablets and laptops rather than phones.
- One fixed shape keeps screen design, art and testing simple.
- A follow camera keeps the door open for phones without redesigning any screen.

## Consequences

- On 16:9 laptops, about a quarter of the width becomes side borders, which need their own design.
- The engine must scale the game cleanly to any screen size.
- Tap targets must be checked on the smallest tablet the game supports.
- If market research shows schools mostly use something else, this decision is revisited in a
  new record.
