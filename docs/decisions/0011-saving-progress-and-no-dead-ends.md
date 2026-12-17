# 0011. Saving progress often, on the tablet first, with no dead ends

- **Status:** Accepted
- **Date:** 2026-12-17
- **Decided by:** David Welte

## Context

Children aged seven or eight are easily discouraged. If the game crashes, or the school's Wi-Fi
drops, they must never lose a riddle they solved or an item they won. Nor should a child ever be
stuck with no way forward.

Each child has three save slots (Student onboarding epic). Game progress belongs to the save slot,
and skill levels belong to the child (decision 0006). School tablets are often shared, so a child
may play on a different tablet from one week to the next.

## Options considered

1. **Save at fixed save points**, such as the home cabin. Simple, but a crash can cost a lot of
   play, and children forget to go back.
2. **Save only on the server.** One true copy, but every save needs a working connection, and
   school Wi-Fi is not always reliable.
3. **Save often on the tablet, and sync with the server** whenever a connection is available.

## Decision

Option 3.

**When the game saves:**

- whenever the hero enters a screen;
- straight after a riddle, or a group of riddles, is solved;
- whenever the hero receives an item;
- whenever a quest step is finished.

A crash therefore costs a few steps at most, never a win. The cabin is home, not a save point.

**Where it saves:**

- **On the tablet first**, so saving is instant and works without a connection.
- **Then on the server**, as soon as a connection is available, so the child can carry on from
  another device.

**Keeping the two copies in step:**

- **At login**, the tablet first fetches the server's copy of the slot and keeps whichever copy is
  **further along**. This protects real progress when a shared tablet still holds an old save.
- **After that**, the tablet's copy is the one that counts, and it is pushed to the server.
- Progress only ever moves forward (items gained, riddles solved, quests finished), so "further
  along" can be measured simply. Playing the same slot on two tablets at once is rare in a
  classroom and is not handled specially at first.
- Skill levels, which belong to the child, are kept in step in the same way.

**No dead ends:**

- From any saved point, the child can always go on. Every item or tool needed to pass a gate can
  always still be obtained, and a push or an ambush never leaves the hero stuck (decisions 0006 and
  0010).

## Reasons

- Frequent saving means a crash never costs a child a win, so they are not discouraged.
- Saving on the tablet first keeps the game working when the Wi-Fi drops.
- Syncing to the server lets a child change tablets.
- Taking the copy that is further along at login stops an old save on a shared tablet from wiping
  out real progress.
- No dead ends means a child can never be stuck and give up.

## Consequences

- Each save records how far along it is, so two copies can be compared.
- The tablet stores only the pseudonymous student number and game data, never names.
- Until the server and database exist, saves stay on the tablet only.
- The quest and screen data need an automated check that every gate's item can always be obtained,
  so no dead end can creep in.
- If children often play one slot on two tablets at once, the syncing is revisited in a new record.
