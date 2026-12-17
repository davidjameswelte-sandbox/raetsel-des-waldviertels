# 0009. Colour palettes in layers: base, region and season

- **Status:** Accepted
- **Date:** 2026-12-17
- **Decided by:** David Welte

## Context

All art is drawn by code (decision 0008), so its colours must be given to the drawing code rather
than written into it. Each region should have its own mood, such as a darker forest, while the
characters and the art style stay the same everywhere. The game should also be able to change
with the seasons, for example with snow in winter or decorations at Christmas.

The "ritterin-shark" prototype had a palette of 36 named colours, but its drawing code mostly
ignored it: 659 colour codes were typed straight into the drawing functions, 281 of them
different. Because the colours were not in one place, the grass function had to check whether it
was in the forest to turn darker.

## Options considered

1. **Colours named by shade**, such as "forest green" and "town green". Easy to start, but nothing
   stops the town using "forest green" by mistake, and every new region needs new names.
2. **A separate full palette per region.** Clear, but every region repeats every colour, and the
   characters could drift apart from region to region.
3. **Colours named by their job, in layers:** one full base palette, with regions and seasons
   changing only the few roles they need.

## Decision

Option 3.

- **Roles, not shades:** colours are named by their job, such as "ink", "grass", "grass shadow",
  "skin" or "roof". There is one role called "grass", never a "forest green". The roles, about
  forty in all, are defined once as a TypeScript type, so a role that does not exist, or a
  misspelled role in a palette, fails the build.
- **Three layers, stacked in this order:**
  1. the **base** palette, which gives every role a colour, drawn from the prototype's look;
  2. the **region** palette, kept in each region's data, which changes only the roles it needs
     (for example darker grass and shadow in the forest, darker still in the scary forest);
  3. the **season** palette, which changes only what the season needs (for example white ground
     and pale skies for snow).
- Roles such as ink and skin are normally left to the base, so characters look like themselves
  wherever the hero goes.
- **Seasons can also add decorations**, such as Christmas hats or pumpkins, as extra objects,
  since those are not colours.
- **Each season can be switched on or off**, later by each school. The first seasons are winter
  snow, autumn harvest and Advent or Christmas. Halloween, if made, is off unless a school
  switches it on, since some of the first customers, Christian schools, may not welcome it.
- **No colour codes in the art files:** drawing code only uses palette roles, and the linter
  forbids colour codes there.
- **Colour never carries meaning alone:** right and wrong are shown with a tick or a cross as well
  as colour, and pairs that matter, such as a path against grass, also differ in texture, so
  children who are colour-blind can tell them apart.

## Reasons

- Roles keep the drawing code free of the story and the place, as decisions 0006 and 0008 require.
- A small set of roles is what makes all the art look like it belongs together.
- Layers mean a new region or season is a few lines of data, not new art code.
- The build and the linter catch mistakes before they reach the game.
- Switchable seasons respect each school's choices.

## Consequences

- The base palette has to be worked out from the prototype's 36 named colours and its many
  typed-in colours, then approved by the owner in the art gallery.
- Changing palettes means redrawing the art cache for that region; this happens during the fade,
  as decision 0008 describes.
- Seasonal decorations need their own art and placement data.
- Per-school season settings wait for the teacher side of the game; until then, seasons are
  switched in the game's configuration.
- RDW-23 sets this up.
