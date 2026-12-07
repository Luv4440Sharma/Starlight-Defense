# Arcane & Starlight Defense

A fantasy-and-sci-fi tower defense game that runs in a single web page. Built phase by phase from the project brief.

**Play:** https://luv4440sharma.github.io/Starlight-Defense/

## Current build: Phase 3 follow-up (pads, waves, combos, abilities)

### Building on pads
- Towers go on glowing hex **build pads**: 12 on Training Grove, 20 in Test mode.
- Tap a free pad and a **ring of towers** opens around it, each with its price (greyed out if you can't afford it). One tap builds. Tap empty ground to close the ring.
- Tap a built tower to open its panel: upgrades, targeting, sell and its ability.
- The tower bar along the bottom is gone, so the board is bigger.

### Waves and coins
- Wave 1 waits for **Start**. After that, a **20 s countdown** starts once the last enemy of a wave is out of the gate, and the next wave starts on its own at zero.
- **Call** sends the next wave early and pays 1 coin for every second left.
- **Interest:** clearing a wave pays 5% of your unspent coins, up to 25.
- **Undo:** towers and upgrades bought during a break (before wave 1, or during a countdown) sell back for 100% until the next wave starts. Everything else sells for 70%.

### Pause and speed
- Pausing shows a slim bar instead of a menu, so you can keep building, upgrading, selling, changing targeting and aiming abilities. **Menu** on the bar opens the full menu.
- Speed cycles 1×, 2× and 3× (bottom right).

### Tower combos
- **Shatter:** a frozen enemy hit for 40 or more takes double damage, and the ice breaks.
- **Overload:** a Tesla Coil hit on a burning enemy makes the burn explode for 30 in a 1.2-tile splash.
- **Crush:** a mortar shell landing on enemies a Gravity Well pulled in the last 2 s blasts 40% wider.
- **Exposed:** after Ion Pulse strips an enemy, every other tower's hits on it ignore armor for 4 s.

### Tier-3 abilities
Every tier-3 branch unlocks an ability with a cooldown. Its button appears in the tower panel and in the ability bar (bottom left). Abilities marked "tap a spot" ask you to tap the map. Cooldowns follow game speed.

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

### From Phase 3
- 12 towers with three tiers; at tier 2 you pick Branch A or B. Tier 2 costs 1.2× the build cost, tier 3 costs 2×.
- Damage types (Pierce, Magic, Energy, Blast), status effects, and targeting per tower (First, Last, Strong, Close).
- **Play** gives World 1 with its three towers and one wave. **Test mode** unlocks all 12 towers on 20 pads with 3000 coins and 12 waves that get tougher, plus +1000 coins and Skip wave in the menu.

## How it's built

- `index.html` is the whole game. Three.js (and its glow add-ons) loads from the jsDelivr CDN, and fonts from Google Fonts, so it needs internet.
- Towers, abilities, combos, rules, enemies, maps, pads and waves live in the `CONTENT` block at the top of the script. New content is added there without changing the engine.
- The simulation runs at a fixed 60 steps per second, separate from drawing, so it plays the same at any frame rate.
- Add `?fps` to the link to show a frame counter.

## Controls (keyboard)

`1`-`9`, `0`, `-`, `=` build on the open (or hovered) pad · `Q` use the selected tower's ability · `T` change target · `U` upgrade to tier 3 · `Enter` or `C` start or call the wave · `Space` pause · `F` speed · `S` sell selected · `Esc` cancel · right-click cancels too
