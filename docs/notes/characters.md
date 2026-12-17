# Notes: how characters are drawn

> **Replaced by decision 0010** (docs/decisions/0010-characters-animals-and-footprints.md), accepted on 17 December 2026. These notes are kept for the record.

Working notes from planning sessions. Not a decision yet: when the character approach is settled,
it becomes a decision record and a story under the Screen engine epic.

## What the prototype does

- One drawing function draws all 19 townspeople. Each character is a "look": a clothing colour,
  an optional apron or beard, a hat or hair, and optionally something held.
- Every person shares the same base: a soft shadow, a rounded-box body, a circle head with two dot
  eyes and two pink cheek dots.
- Looking left or right slides the eyes a few pixels; facing away hides the face.
- Everyone bobs gently, slightly out of step with each other. Children are the same drawing at
  four fifths of the size.
- Each look's hat and hair is one-off code with typed-in colour codes, so parts cannot be shared.

## Agreed so far (16 December 2026)

- **A parts library:** bodies (such as a robe, overalls, a dress, armour), hair styles, hats,
  aprons and things to hold, each drawn once and usable by any character.
- **Characters as data:** a character is a list of parts and palette colour roles, not code.
  Colours come only from the palette (see RDW-23).
- **Named characters are designed by hand.** Every character with a name, lines or a part in the
  story gets its own look, and no two look alike.
- **Background villagers can be random.** Extras with no name, no lines and no story are put
  together from random parts.
  - Their randomness is fixed, the way the grass tiles are: the same villager stands in the same
    place, dressed the same way, on every visit. Otherwise it feels glitchy rather than lively.
  - Some parts are reserved for named characters only (for example Omi's shawl), so no random
    extra ever looks like one of them.
- **The heroes stay special:** built on the same base but with more detail, in the three views of
  decision 0008 (front, back and side).
- **The prototype's family characters stay in the prototype.** Mama, Papa and the newborn (named
  in the prototype's code) are the owner's family. The new game gets its own invented cast.
