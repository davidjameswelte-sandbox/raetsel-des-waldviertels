# 0008. Art drawn by code in the prototype's style, drawn once per region

- **Status:** Proposed
- **Date:** 2026-12-16
- **Decided by:** David Welte

## Context

The game needs art for ground tiles, scenery, objects, characters, sky creatures, icons and the
screen's tools. There is no budget for an artist.

The "ritterin-shark" prototype contains no image files apart from one portrait. Every picture is
drawn by program code from simple shapes (circles, ovals, rounded boxes and curves), using a fixed
palette and a dark outline around almost everything. Over a hundred drawing functions, such as
"drawTree" and "drawKnight", build a consistent picture-book look that stays sharp at any size.
The owner liked this look: everything matched and belonged together.

Two problems showed up in the prototype:

- Everything is redrawn from shapes about sixty times a second. That works on a good tablet, but
  cheaper school tablets would feel it, and so would their batteries.
- Some drawing code checks the story or the place: the grass function, for example, picks a
  darker colour if the scene is a forest or a dark area.

## Options considered

1. **Picture files from an artist.** The richest look, but an extra cost the project cannot carry.
2. **Picture files from an AI image tool.** No artist's fee, but a consistent style across
   hundreds of pictures is hard to keep, and every change means new pictures.
3. **Code-drawn art, redrawn every frame**, as in the prototype. The look is liked, but it wastes
   power on cheaper tablets.
4. **Code-drawn art, drawn once into images held in memory**, then stamped onto the screen.

## Decision

Option 4: **all art is drawn by code in the prototype's style**, with a fixed palette and dark
outlines, and **each piece is drawn only once into an image held in memory**. The game then stamps
those images, which is as fast as using picture files.

- **Per region:** the art for a region is drawn when the hero enters it, not the whole game at
  once, so loading stays quick and memory stays low on older tablets. The game starts drawing the
  next region's art quietly while the hero is near its border, and any remaining drawing happens
  during the fade between screens.
- **Animation as flip books:** animated things, such as swaying wheat or the eagle's wings, get a
  few frames each, drawn once and shown in turn.
- **No story in the drawing code:** the drawing code never checks the story, the place or the
  game's state; it only draws what it is told, in the colours it is given. Where the colours come
  from (palettes, regions and seasons) is decided separately in decision 0009.
- **Heroes in three views:** each of the four heroes is drawn from the front, the back and the
  side, with the side view flipped for left and right. Walking is shown with the prototype's
  gentle bob up and down rather than full walking frames, which keeps the drawing work small and
  suits the picture-book look.
- The prototype's drawing functions can be used as a starting point, rewritten to follow these
  rules. The prototype's title portrait is not carried over: it was made for the owner's family
  only.

## Reasons

- It keeps the look the owner liked, at no cost for an artist.
- Code-drawn art stays consistent and can be extended quickly by Claude Code.
- Drawing once and stamping is as fast as real images, which suits cheaper school tablets.
- Drawing per region keeps loading and memory small.
- Keeping story checks out of the drawing code follows decision 0006: the engine knows nothing
  about the story.

## Consequences

- The engine needs an art cache: drawing a region's art into memory, keeping it, and freeing it
  when no longer needed.
- Each piece of art has a size, a number of animation frames and the palette colours it uses.
- The art is limited to what can be built from simple shapes. A richer style would need a new
  decision.
- The cached images must be drawn at the device's screen sharpness, so they stay crisp on sharp
  displays.
- A short **art style guide** in docs records the look that so far lives only in the prototype's
  code: the palette, outline thickness, proportions for characters and how the light falls. New
  art follows it, so it keeps belonging together, and the art gallery is where it is checked.
