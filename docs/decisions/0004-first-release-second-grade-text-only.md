# 0004. First release: second grade, text only, heroes addressed by title

- **Status:** Accepted
- **Date:** 2026-12-16
- **Decided by:** David Welte

## Context

The game is meant for Austrian primary school years 1 to 3, but the first release has to stay
small enough to finish at 4 to 6 hours a week. Several choices about who plays and how the game
speaks to them affect the art, the text, the adaptive logic and data protection.

- Many first-graders cannot read yet in the autumn term. In a text-only game a maths riddle would
  become a reading test for them, and the adaptive logic could not tell a maths difficulty from a
  reading one.
- The "ritterin-shark" prototype was made for a second-grader and worked well at that level.
- Recorded audio for every line would add a lot of work before the first release.
- If children can type a name for their hero, many will type their real name, and the game would
  store personal data despite the pseudonymous student numbers.
- The first customers are expected to be Christian schools, and the heroes should follow
  traditional roles: each hero comes as a boy or a girl.

## Options considered

1. **Target audience:** all of years 1 to 3 at once; or second grade first, adding support for
   first-graders later.
2. **Text and audio:** text with an optional speaker button from the start; or text only, with
   audio added later.
3. **Heroes:** knight, princess and dragon; knight, wizard and dragon; animal heroes such as a
   fox, a bear and an owl; or knight and prince, each as a boy or a girl.
4. **Names:** free typing; a name picker or name generator; or no names, with characters
   addressing the hero by title.

## Decision

- **Audience:** the first release is aimed at **second grade** (2. Schulstufe). Support for
  first-graders, such as audio and more picture-based riddles, comes in a later release.
- **Text only:** the first release has **no audio**. Riddle texts stay very short and lean on
  pictures. Every line of text is stored under an ID in one place rather than written into the
  code, so audio (and other languages) can be added later without rewriting the game.
- **Heroes:** the child chooses a **Ritter**, **Ritterin**, **Prinz** or **Prinzessin**: first the
  hero (knight or royal), then boy or girl. There is no dragon hero; dragons stay characters in
  the world.
- **No names:** the child does not name the hero. Characters address the hero by title, for
  example "Hallo, Ritterin!". Children never type free text anywhere in the game.

## Reasons

- Second grade matches the prototype and lets a text-only game work without testing reading
  instead of maths.
- Text only keeps the first release small; text IDs keep the door open for audio.
- Four hero versions keep the art manageable and fit the expected first customers.
- No names and no free text means no risk of children entering personal data, and every line
  needs at most four versions instead of one per name.

## Consequences

- First-graders, and second-graders who read poorly, are not well served until audio is added.
- Every line that addresses the hero needs four versions. In German this affects more than the
  title (for example "tapferer Ritter" and "tapfere Ritterin"), so the text system must support
  these variants from the start.
- The art needs four hero figures.
- The first release covers the skill ladder up to the second-grade steps (N1 to N3, A1 to A7,
  M1 to M5); third-grade steps come later.
- A dragon hero or a name picker can return later through a new decision record.
