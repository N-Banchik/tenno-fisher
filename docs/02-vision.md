# Vision (v0.1, polished draft)

## One-line pitch
Fight hordes of enemies with combo-driven weapons you rebuild with mods, in a cel-shaded world that visibly changes as you win. Co-op comes later.

## Decisions so far
- Genre: action, hack and slash RPG
- Enemies: hordes (crowd fighting)
- Combat: combos
- Weapons: several choices, changed by mods
- Crafting: some, Warframe-like
- Art: cel-shaded
- Co-op: later (but planned from day one)

---

## Design pillars
Every feature must serve at least one pillar. If it serves none, cut it.

1. **Horde power fantasy**
   Dozens of enemies on screen. You feel like a storm.
2. **Combos that work on crowds**
   Combos are about *controlling and clearing groups*, not only duelling one target.
3. **Weapons you build**
   Mods change how a weapon *behaves*, not only its numbers.
4. **The world remembers**
   Your kills visibly change the place.
5. **Co-op ready**
   Systems are designed so 2 to 4 players can share them later.

---

## The big tension: hordes vs. combos
Combo games (DMC) are about precision on a few enemies. Horde games (Dynasty Warriors) are about mowing many. Fix this on purpose:

- **Three enemy tiers**
  - *Fodder:* dies in 1 to 2 hits. Exists to feed combos and the kill counter.
  - *Elites:* need a combo or a mod effect. Break up the mowing.
  - *Bosses:* skill checks, more DMC-like.
- **Combo moves are area moves:** sweeps, launchers, pulls, slams. A combo hits a group, not one target.
- **Style meter comes from chains:** kills in a row, variety of moves, no damage taken.
- **Hit feel is everything:** hit-stop, sound, screen shake, enemies flying. Test this before anything else.

---

## "Kills change the world" (the signature idea)
This is what makes the game different. Make it concrete and cheap:

- Each zone has a **liberation meter** (a single number, 0 to 100%).
- Kills fill the meter.
- The meter drives things the player can see and feel:
  - **Colour and lighting:** the zone goes from dull, corrupted tones to bright, vivid ones. Cel-shading makes this cheap (palette and shader values).
  - **Props:** dead trees heal, banners rise, ruins rebuild, enemy structures collapse.
  - **Gameplay:** enemy spawners shut down, shortcuts open, allies appear, new loot spots unlock.
  - **Persistence:** the change stays when you return to the zone.
- Because it is one number driving many effects, it is easy to build, tune and sync in co-op.

Open question: do enemies come back over time, or does the zone stay clear?

---

## Core loop
1. Pick a **weapon** and **mods** in the hub.
2. Drop into a **zone**.
3. Fight **hordes**, chain combos, complete an objective.
4. Collect **resources** and **mods**.
5. Watch the **zone change**.
6. Return to the hub. **Craft** and upgrade.
7. Repeat with a stronger build and a harder zone.

---

## Weapons and mods

**Weapons**
- Each weapon type has its own combo tree and feel. Example types: fast blades, heavy hammer, long spear, chain weapon.
- Start with 2 or 3. Quality over quantity.

**Mods change behaviour** (this is the fun part)
A mod is built from simple parts, so we can make many of them from data:

| Part | Examples |
|---|---|
| **Trigger** (when) | on 3rd hit, on kill, on dodge, on launch, every 10 seconds |
| **Effect** (what) | shockwave, chain lightning, pull enemies in, explode, leave fire trail |
| **Modifier** (how) | bigger area, more targets, longer duration, element type |

- Example: *"On 3rd hit → shockwave that pulls enemies in."*
- Warframe-style **capacity**: each mod costs points, and a weapon has limited capacity. This forces build choices.
- Keep a few simple **stat mods** too (damage, speed), but behaviour mods are the star.
- Rule: if a mod only adds "+10% damage", it is boring. Prefer mods that change what you *do*.

**Crafting (keep it light)**
- Enemies and zones drop resources.
- Craft weapons and mods in the hub.
- Upgrade mods with duplicates or resources.
- **No long wait timers.** Warframe-style timers add friction, not fun.

---

## Co-op (later, but plan now)
- Target: 2 players first, up to 4 later.
- Hardest problem: **syncing many enemies** over the network. Plan for this early.
- Design choices to make now so co-op is possible later:
  - Keep game rules in data and code that does not depend on rendering.
  - Keep enemy AI simple and cheap for fodder.
  - Make the liberation meter shared state.
  - Pick an engine with good networking support (see next steps).
- Do **not** build networking in the first prototype. Just avoid blocking it.

---

## Art direction: cel-shaded
- Bold outlines, flat colours, strong silhouettes.
- Enemies must read clearly in a crowd. Use colour coding by tier.
- The liberation meter uses the palette shift as its main signal.
- Keep a small, fixed palette per zone. This helps consistency, especially with AI-made concept art.
- Make a one-page **style guide** early (colours, line thickness, shapes).

---

## Scope plan (build in this order)

| Phase | Goal | Test question |
|---|---|---|
| 0. Prototype | 1 weapon, 1 empty arena, 50 dummy enemies | Is mowing a crowd fun? |
| 1. Combat slice | Full combo, dodge, 3 enemy tiers, hit feel | Do combos feel good on a crowd? |
| 2. Mods | 5 to 10 behaviour mods, mod screen | Do builds feel different? |
| 3. World change | Liberation meter on 1 zone | Does it feel like we made a change? |
| 4. Crafting + loop | Hub, resources, craft, 2 weapons | Do we want to play another run? |
| 5. Co-op | 2 players, shared zone | Does it hold up with hordes? |

Do not start a phase until the previous test says "yes".

---

## Risks
- **Too big.** This is a lot. Mitigation: phases above.
- **Hordes and performance.** Many enemies need cheap AI and good rendering tricks.
- **Co-op sync.** Hardest part. Delay it, but keep the door open.
- **Animation cost.** Many weapons mean many animations. Start with 2 or 3.
- **Balance of mods.** Mods can combine into broken builds. Use data tables so we can tune fast.
- **Art consistency with AI help.** Use a style guide and a fixed palette.

---

## Open questions
1. **Setting and tone?** Sci-fi, fantasy, mixed? Serious or comic?
2. **Camera?** Third-person behind the character, or a pulled-back angled view (easier for hordes, easier co-op)?
3. **Engine?** Should be chosen next. Needs: many enemies, good networking later, cel-shader support.
4. **Run structure?** Linear missions, or open zones you return to?
5. **Does the zone stay cleared**, or do enemies return?
6. **Name of the game?** (The repo name is only a working title.)
7. **Who does what?** Code, art direction, design, writing.

## Suggested next steps
1. Answer the open questions above (especially camera and setting).
2. Pick the engine.
3. Build Phase 0: one weapon, one arena, lots of dummy enemies. Judge the hit feel.
