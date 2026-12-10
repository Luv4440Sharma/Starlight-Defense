# Arcane & Starlight Defense

A fantasy-and-sci-fi tower defense game that runs in a single web page. Built phase by phase from the project brief.

**Play:** https://luv4440sharma.github.io/Starlight-Defense/

## Current build: Phase 9 (all phases built)

### Phase 9: polish
- **Tutorial:** the first time you start Training Grove a coach card walks you through pads, towers, calling waves, upgrades and your hero, with a gold ring on what to tap. Skip it any time; Settings can queue it again.
- **Codex** (title screen or the pause menu): every tower with its stats, both branches and abilities; every raider and boss with health, speed, armor, resistances and boss moves; every hero. Towers and heroes open with their world, raiders and bosses once you have met them.
- **Random map:** pick a world (any world you have opened), size (small, medium, large), 1 to 3 gates and a mode. Each seed builds a new winding road, side gates that open partway through (the number on the orange gate is the wave it opens), pads where they cover the most road, and 15 waves ending in that world's boss. "New map" rolls another seed; Restart replays the same one.
- **Endless:** the same random maps, but waves never stop: they keep getting tougher, with a boss every 10 waves. Your best run is saved.
- **Mutators** (random and endless): Thick Hides (+40% health), Haste (+20% speed), Brittle Core (10 fewer shards), Lean Purse (40% fewer coins), No Interest, plus two helpers, Bounty (+50% coins) and Bulwark (10 extra shards). The Threat number adds them up.
- **Hit impact:** heavy blows freeze the game for a blink (boss kills, headshots, big hits on bosses, killing a Mech); health bars slide down with a pale strip that drains after them; crits and big hits pop their numbers over the raider. Settings can turn the freeze (with screen shake) and the numbers off.
- **Balance pass:** every campaign map has a health knob (`diff`), tuned with a simple bot that builds on every pad and upgrades evenly, never uses abilities and leaves the hero where it starts. The bot wins every map; early maps leave it most of its shards, the World 4 maps about half, so a player using abilities and the hero has room for 3 stars.

### Phase 8: sound
- Every tower shot, raider death, blast, boss move, shard theft, wave start and wave clear has its own effect, made in the browser by a tiny synth adapted from [ZzFX](https://github.com/KilledByAPixel/ZzFX) by Frank Force (MIT licence). Effects pan toward where they happen and are rate-limited so big waves stay clean. Laser beams hum while they burn.
- Each world (and the title screen) has its own looping tune played live with Web Audio: forest in D dorian, citadel in A harmonic minor, starport as E minor synthwave, hive in C# phrygian. Calm between waves, drums during a wave, harder while a boss is out, and short tunes for winning and losing.
- The speaker button in the top bar (or **M**) mutes everything. Settings has Sound on/off and separate Music and Effects sliders. Sound starts on your first tap or key press, because browsers require one.

### Phase 7: maps
- 20 campaign maps, 5 per world. Roads are curves now, with rounded bends and a gentle wander, sunk into the ground with banks on each side.
- Each world has its own board: mossy deck in the forest, flagstones in the citadel, dusty landing pads in the starport, living cells in the hive, each with its own road surface, light, fog and scenery around the edges.
- Maps can have several gates, loops and roads that cross, and gates that tear open partway through a map ("A new rift opens"). Side roads join the main road and share it to the core.
- Maps are data: waypoints, pads and a one-line-per-wave script (for example `g12/.8 s4/1.4@4 >a *1.2` = 12 goblins every 0.8 s, 4 skeletons every 1.4 s starting at 4 s, taking turns on every open road, with 20% more health).

### Phase 6: progression
- **Campaign:** four worlds of five maps. Winning a map opens the next; the world's fifth map is its boss, and beating it opens the next world with its three towers (and a hero in worlds 1 to 3).
- **Stars:** 1 for a win, 2 for keeping half your shards, 3 for keeping 85%. After a first win, two challenges open per map for a bonus star each: **Overclock** (raiders +60% health, +15% speed) and **Purist** (no hero, towers stop at tier 2). Up to 100 stars.
- **Star perks:** 11 perks bought with stars and refundable at any time (starting coins and shards, cheaper upgrades, more interest, better sell value, faster cooldowns, hero starts at a higher level, shards float home faster, bigger early-call bonus, a seventh tower slot, and a prototype tower from the next world).
- **Loadout:** before each map pick your hero and up to 6 towers (7 with the perk).
- **Report card:** stars, shards kept, time, kills, coins, waves called early, damage by tower with the MVP, and anything you unlocked.
- Everything saves in the browser.

## Phase 5 (heroes)

### Heroes
Pick one hero before each map (the picker comes after Play or Test; your last pick is remembered). The hero walks where you send it, attacks raiders in range on its own, and has two abilities plus a passive. Raiders are thieves and never fight back, so heroes have no health; the Troll King's Stomp still stuns a hero within 2.5 tiles for 3 s.

| Hero | Attack | Ability 1 | Ability 2 (from level 2) | Passive |
| --- | --- | --- | --- | --- |
| **Lyra Emberhand** (fire mage, ranged) | Firebolt: 22 Magic every 1 s, range 3, small splash, hits flying | **Fireball** (tap a spot): 140 Magic in a 1.2-tile blast, then a 3 s burn · 20 s | **Ember Rain** (tap a spot): burns everything in a 2.2-tile circle for 5 s · 40 s | **Kindling:** towers within 2 tiles fire 10% faster |
| **Brother Aldric** (holy warrior, close range) | Hammer: 40 Magic every 1.3 s around his target, +50% on undead, holds raiders | **Holy Ward:** a dome over the core for 10 s; raiders can't take shards and wait outside · 60 s | **Smite** (tap any raider): 300 Magic anywhere on the map · 35 s | **Restoration:** after each cleared wave the core regrows 1 lost shard |
| **Commander Vex** (tactician, long range) | Rail rifle: 34 Pierce every 1.2 s, range 4, ignores armor, hits flying | **Sky Lance** (tap a spot): after 1.5 s, 220 Blast in a 1.5-tile circle · 35 s | **Rally Call:** towers within 2.5 tiles fire 50% faster for 8 s · 45 s | **Requisition:** towers and upgrades cost 10% less |
| **Nova-7** (android, close range, fastest) | Twin blades: two 12 Energy hits every 0.6 s, holds raiders | **Cloak:** raiders within 2.5 tiles walk back the way they came for 4 s (bosses ignore it) · 30 s | **Static Burst** (tap a spot): stuns a 1.8-tile circle for 2 s (bosses 1 s) · 25 s | **Scavenger:** 1 extra coin per kill |

- **Moving:** tap the hero (or its button), then tap the board. It walks at 2.2 tiles a second (Nova-7 at 3), on the road or any open tile; a tap on a pad sends it to the road beside it. It doesn't attack while walking.
- **Holding:** Aldric and Nova-7 hold the raider they're hitting in place, up to 2 s per raider. Bosses can't be held.
- **Levels (fresh every map):** each kill gives XP equal to its coins, double when the hero lands it. Levels 2 to 5 need 40, 120, 240 and 400 XP. Every level adds 15% to attack and ability damage; level 2 unlocks the second ability, levels 3 and 4 upgrade one ability each, and level 5 doubles the passive.

| Hero | Level 3 | Level 4 | Level 5 |
| --- | --- | --- | --- |
| Lyra | Fireball 1.6 tiles, leaves burning ground | Ember Rain lasts 8 s | Kindling 20% |
| Aldric | Holy Ward lasts 15 s | Smite jumps to 2 more raiders | Restores 2 shards a wave |
| Vex | A second Sky Lance lands 1 s later | Rally Call lasts 12 s | 15% off |
| Nova-7 | Cloak lasts 6 s over 3 tiles | Stunned raiders are also Exposed for 4 s | 2 extra coins per kill |

- **Calling a wave early** also takes the seconds left off the hero's cooldowns.
- **Shard guard:** shards a raider drops can't be grabbed while the hero stands within 1.5 tiles, and they float home twice as fast (they glow in the hero's colour).
- **On screen:** bottom left, the hero's face in a ring that fills with XP, its level, and its two ability buttons (the second shows "L2" until it unlocks). Tower abilities sit to the right of them. Levelling up shows a golden burst and what got better.
- **Test tools:** the Test menu has a Hero row to switch hero on the spot, set its level from 1 to 5, and refill its cooldowns.

## Phase 4 (raiders, bosses and core shards)

### Core shards (replace lives)
- The energy core holds **20 shards** in Play and **50** in Test mode. They orbit the crystal, and the crystal dims as they go.
- A raider that reaches the core takes as many shards as it can carry (1 for most, 2 for a Mech, 3 for a boss), turns round and runs for the gate. If the core is empty it turns back empty-handed.
- Kill a carrier and its shards drop on the road, then **float home** at 1.5 tiles a second. Any raider with room that touches a loose shard grabs it and heads for the gate.
- A carrier that gets out of the gate loses those shards for good. **The core falls when every shard is lost.** Finish with none lost for a **Flawless** win.
- The HUD shows shards at the core, plus "N out" in amber while some are being carried or floating home. Carriers wear their glowing shards.
- "First" targeting now means "closest to stealing a shard": a raider running home with shards counts as further along than one still walking in.

### Raiders

| Raider | Health | Speed (tiles/s) | Armor | Takes | Carries | Coins | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Goblin | 50 | 1.85 | 0 | Full damage | 1 | 5 | Quick and fragile, comes in packs |
| Skeleton | 110 | 1.3 | 1 | Pierce −40% | 1 | 8 | Falls apart when killed |
| Wraith | 90 | 1.6 | 0 | Pierce, Energy, Blast −40% | 1 | 10 | 1 in 4 non-Magic hits miss; towers boosted by a tier-3 Far Rune never miss |
| Drone | 70 | 2.3 | 0 | Energy −50% | 1 | 8 | Flies: Fire Brazier, Thornwall and Plasma Mortar can't hit it |
| Mech | 600 | 0.85 | 10 | Full damage | 2 | 30 | Beams, burns, bleeds and auras ignore armor; Ion Pulse strips it; Exposed hits go straight through |
| Swarmling | 24 | 2.2 | 0 | Blast +50% | 1 | 2 | Comes 20 to 30 at a time |

Armor takes that many points off every hit.

### Bosses
Every boss carries 3 shards and has three **marks** at 75%, 50% and 25% health. Crossing a mark triggers its move after a short wind-up (the boss stops and glows). A tier-3 **Ion Pulse Disruptor** cancels the next boss move, once every 15 s.

| Boss | Health | Speed | Armor | Coins | Move |
| --- | --- | --- | --- | --- | --- |
| Troll King | 3,500 | 0.7 | 3 | 150 | **Stomp** at each mark: towers within 2.5 tiles stop working for 3 s. After the last stomp he enrages and walks 40% faster. |
| Lich Warlord | 3,000 | 0.75 | 0 (Magic −40%) | 150 | **Raise Dead:** 3 Skeletons every 20 s, and a ring of 6 at each mark. Raised skeletons count toward the wave. |
| Mech Titan | 4,000 hull + 1,500 shield | 0.65 | 6 (hull) | 200 | The hull takes no damage until the shield breaks. **Shield Reboot** at each mark brings it back with 1,000. Tesla Overcharge does +50% to shields; Ion Pulse strips them. |
| Hive Queen | 5,500 | 0.6 | 2 | 250 | **Brood:** 6 Swarmlings every 15 s. At each mark she releases 14 and heals 15% over 3 s. |

### On screen
- **Next-wave strip** under the wave button: a chip per raider type with its count and badges (P, M, E, B for damage it resists or is weak to, wings for flying, and its armor), a red BOSS chip, and the wave's health boost. Tap a chip to open that raider's card.
- **Raider card:** tap any raider on the road (or a chip) to see its health, speed, armor, what damage it takes, dodge, flying, what it carries and its reward. For a raider on the road it also shows live health, what it is doing (heading for the core, running home with shards, winding up a move) and its effects (frozen, slowed, burning, exposed and so on). A ring marks it on the road.
- **Boss bar** under the HUD while a boss is out: health, the Titan's shield in blue, the three marks, and the move name when it fires.
- On short phone screens the card gets a close button in its corner, and the next-wave strip slides left so a side panel never covers it.

### Modes
- **Play:** Training Grove, 6 waves of Goblins and Skeletons with the **Troll King** at the end. World 1 towers only (Arcane Archer, Fire Brazier, Frost Obelisk). All four heroes can be picked until world unlocks arrive in Phase 6.
- **Test mode:** all 12 towers on 20 pads, 3000 coins, 50 shards, and 12 waves that tour every raider and all four bosses. Ordinary raiders get 10% more health each wave. The menu has **Test tools**: +1000 coins, Skip wave, and **Send from the gate**, which sends any raider or boss (they come out when you resume).

### From earlier phases
- **Building:** tap a glowing pad and pick a tower from the ring. Tap a tower to upgrade it, change targeting, sell it, or use its tier-3 ability. Tier 2 costs 1.2× the build cost, tier 3 costs 2×; at tier 2 you pick Branch A or B.
- **Waves and coins:** Start sends wave 1, then a 20 s countdown runs between waves. **Call** sends the next wave early and pays 1 coin per second left. Clearing a wave pays 5% interest on unspent coins (up to 25). Towers and upgrades bought during a break sell back for 100% until the next wave starts; otherwise 70%.
- **Pause and speed:** pausing shows a slim bar, so you can keep building and aiming; **Menu** opens the full menu. Speed cycles 1×, 2× and 3×.
- **Damage types** (Pierce, Magic, Energy, Blast), status effects, and targeting per tower (First, Last, Strong, Close).
- **Combos:** Shatter (big hit on a frozen raider), Overload (Tesla on a burning raider), Crush (mortar on raiders a Gravity Well pulled in), Exposed (Ion Pulse strip lets other towers ignore armor).

#### Tier-3 abilities

| Tower | Branch A | Branch B |
| --- | --- | --- |
| Arcane Archer | Headshot | Rain of Bolts (tap a spot) |
| Fire Brazier | Firestorm | Phoenix Dive |
| Frost Obelisk | Deep Freeze | Brittle Burst |
| Rune Shrine | Battle Hymn | Starsight |
| Thornwall | Thorn Snare | Hemorrhage |
| Ballista | Ram Shot | Bolt Storm |
| Tesla Coil | Thunderstrike (tap a spot) | EMP |
| Laser Turret | Overdrive | Light Fan |
| Plasma Mortar | Orbital Strike (tap a spot) | Carpet Bomb (tap a spot) |
| Gravity Well | Black Hole (tap a spot) | Time Dilation |
| Drone Hive | Launch Swarm | Missile Barrage |
| Ion Pulse | Null Field | Ion Storm |

Towers stunned by the Troll King's stomp show "zz", and their abilities wait until the stun wears off.

## How it's built

- `index.html` is the whole game. Three.js (and its glow add-ons) loads from the jsDelivr CDN, and fonts from Google Fonts, so it needs internet.
- Towers, abilities, combos, rules, raiders, bosses, maps, pads and waves live in the `CONTENT` block at the top of the script. New content is added there without changing the engine.
- Every hero, raider and boss is modelled in code (no model files): each has its own walk or hover animation and its own attacks, casts or death. The hero pictures in the picker are renders of those same models, stored in the page.
- Heroes, their abilities and their level-ups are data in `CONTENT.heroes`.
- The simulation runs at a fixed 60 steps per second, separate from drawing, so it plays the same at any frame rate.
- Add `?fps` to the link to show a frame counter.

## Controls

**Touch or mouse:** tap a pad to build, tap a tower for its panel, tap a raider or a next-wave chip for its card, tap your hero then the board to move it, tap empty ground to close.

**Keyboard:** `1`-`9`, `0`, `-`, `=` build on the open (or hovered) pad · `Q` use the selected tower's ability · `H` select the hero · `E`, `R` hero abilities · `T` change target · `U` upgrade to tier 3 · `Enter` or `C` start or call the wave · `Space` pause · `F` speed · `S` sell selected · `Esc` cancel or close the card · right-click cancels too · in the hero picker `1`-`4` pick and `Enter` starts
