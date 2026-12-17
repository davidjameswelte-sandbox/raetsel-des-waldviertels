# 0010. Characters, animals and footprints on the grid

- **Status:** Proposed
- **Date:** 2026-12-17
- **Decided by:** David Welte

## Context

The game needs many people and animals, plus larger things such as a dragon, houses, a castle or
a tower, all on the 16 by 12 grid (decision 0005) and drawn by code (decisions 0008 and 0009).
The working notes in docs/notes/characters.md and docs/notes/animals.md collected what the
"ritterin-shark" prototype did and what was agreed in planning.

From the prototype:

- One drawing function drew all 19 townspeople from a shared base (shadow, rounded body, round
  head with dot eyes and pink cheeks), with a different clothing colour, hat or hair, apron, beard
  or held item for each. Each hat and hair style was one-off code, so parts could not be shared.
- Looking left or right slid the eyes; facing away hid the face. Everyone bobbed gently.
- Animals wandered within two tiles; wild boars bumped the hero back one square; Minka the cat
  chased Pip the mouse along a fixed route.
- Some characters were the owner's own family.

## Options considered

1. **Draw every character and animal by hand**, as separate drawings. Full control, but slow, and
   dozens of villagers would cost as much as the story characters.
2. **Generate all characters at random** from parts. Cheap, but named characters would not feel
   special, and could look alike.
3. **A parts library, with named characters designed by hand and background extras put together
   at random**, and animals given behaviours chosen in the data.

## Decision

Option 3.

**People**

- A **parts library** holds bodies (such as a robe, overalls, a dress or armour), hair styles,
  hats, aprons and things to hold. Each part is drawn once and can be used by any character, in
  palette colours (decision 0009).
- **A character is data:** a list of parts and colour roles, not code.
- **Named characters are designed by hand.** Every character with a name, lines or a part in the
  story has its own look, and no two look alike.
- **Background villagers can be random:** extras with no name, no lines and no story are put
  together from random parts. Their randomness is fixed, so the same villager stands in the same
  place, dressed the same way, on every visit. Some parts are kept for named characters only (for
  example Omi's shawl), so no extra looks like one of them.
- **The heroes** use the same base with more detail, in the three views of decision 0008.
- **The prototype's family characters stay in the prototype.** The new game has its own invented
  cast.

**Animals**

- **Story animals** act like characters: they can talk, and give riddles. **Background animals**
  bring a place to life.
- Each animal chooses one **behaviour** in the data: wander in a small area, flee when the hero
  comes close, push the hero away, follow the hero, or stay put. A new animal needs no new code.
- Tapping an animal gives a **small reaction**, such as a hop or a speech bubble with a heart.
- **A push is always safe:** it never moves the hero somewhere she gets stuck, and never blocks
  the only way through.
- **Animals can carry riddles**, for example a lost lamb the hero leads home by solving riddles
  along the way. These riddles go through the adaptive system like any other.
- Sky creatures such as the eagle are not animals in this sense: they belong to the sky layer of
  decision 0006 and cannot be tapped.

**Footprints on the grid**

- Ordinary people and animals **take up one square**. Their drawing may spill over its edges (a
  cow or a bear may look bigger than one tile), but they block only their own square.
- **Special characters**, such as Funki the dragon, have a **footprint** of several squares, for
  example two by two or three by two, and block all of it.
- **Buildings** are single objects with a footprint, such as four by three for a house. They block
  those squares and have one door square leading inside, with a compass direction (decision
  0007).
- **Roofs and tops of tall buildings** go on the overhead layer (decision 0006), so the hero can
  walk behind them and be hidden for a moment.

## Reasons

- A parts library makes dozens of characters cheap while keeping them in one style.
- Hand-designed named characters keep the story's cast special and recognisable.
- Fixed randomness makes the extras feel lively rather than glitchy.
- Behaviours in the data follow decision 0006: the engine knows nothing about the story.
- One square for most things keeps walking, blocking and pushing simple; footprints handle the
  few big things properly.
- Keeping the owner's family out of the game protects their privacy.

## Consequences

- The parts library, the character data format and the animal behaviours need building, and the
  art gallery should show every part and every animal.
- Screen data needs footprints, door squares and overhead pieces for buildings and big
  characters, and an automated check that nothing overlaps.
- The working notes on characters and animals are replaced by this record.
