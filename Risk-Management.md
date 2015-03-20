# Technical Risks

- **OUYA Support:** The path to OUYA controller integration is not that clear.
  - [ ] @ashes999 to spec it out with a proof-of-concept (walking around on the map). `960x540` should scale well (1.5x or 2x on OUYA).
- **It's not moddable:** Is a data-driven architecture with JSON maps/etc. enough? Will it be a crying shame if we can't mod the built-in game events? Discuss and figure it out. If events are just messages, we might be able to do something.
- **"Enginitis":** Make the concrete game first, then worry about all this moddable stuff.
- **It's a big game to make:** Focus intensely on the MVP and cut scope aggressively to get it small.
- **Animation:** Can we make polished animations for this easily? Scope it out together.
- **Scope:** This game is huge. Keep working on making it small enough to get done.
- **Core Features:** Nail these down. We need this before we can figure out how to make distinct worlds.

# Content Risks

- **Rework:** Finalize the story and major events, agree together, and move forward.
- **Animation Quality:** We need a proof-of-concept to verify that we can make quality animation.
  - [ ] `@ashes999` to make a proof-of-concept where the user can walk around, and press a button to attack.
  - [ ] `@silatsaif` to use it to test and tweak a placeholder sword-attack animation
- **Game Size:** Is `960x540` big enough? Does it look good? Should we do this and scale up to 2x on OUYA, or make the game `1920x1280` and scale down for desktops?
  - [ ] `@silatsaif` to use the PoC above and come up with good tile and character sizes
  - [ ] `@silatsaif` to experiment. Is just looking left/right good enough? Do we need looking up/down too? What about diagonals?
- **Distinct Worlds:** If it's procedurally-generated, how do we create unique, distinct worlds? What are the parameters we use? Eg. materials (gold vs. silver), skills, special items (rainbow sword vs. arcane axe)? Monsters? Monster types? Discuss.