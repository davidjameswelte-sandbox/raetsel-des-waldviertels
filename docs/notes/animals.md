# Notes: how animals behave

> **Replaced by decision 0010** (docs/decisions/0010-characters-animals-and-footprints.md), accepted on 17 December 2026. These notes are kept for the record.

Working notes from planning sessions. Not a decision yet: when the animal approach is settled, it
becomes a decision record and a story under the Screen engine epic.

## What the prototype does

- Austrian wildlife lives in the forest screens: deer, roe deer and fawn, hare, wild boar,
  hedgehog, squirrel, eagle owl, fire salamander, and Flocke the fox.
- Most animals take a slow step now and then, staying within two tiles of where they started.
- Wild boars charge if the hero gets too close and bump her back one square. It is harmless.
- At the wishing well, the animals watch and cheer each right answer.
- On Franz's farm, Minka the cat chases Pip the mouse along a fixed route and never catches him.
- The player could interact with the animals, with small reactions depending on the animal.

## Agreed so far (16 December 2026)

- **Story animals and background animals**, the same split as for people. Story animals, such as
  a fox who gives a riddle, act like characters. Background animals bring a place to life.
- **A small set of behaviours**, chosen per animal in the data, with no new code for a new animal:
  - wander in a small area
  - flee when the hero comes close
  - push the hero away (like the wild boar)
  - follow the hero
  - stay put
- **A little reaction when tapped**, such as a hop, or a speech bubble with a heart.
- **Pushing is always safe:** a push never moves the hero somewhere she gets stuck, and never
  blocks the only way through.
- **Animals can carry riddles.** For example, a lost lamb that the hero leads home by solving
  riddles along the way. These riddles go through the adaptive system like any other.
