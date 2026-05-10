# Green Ford V2 — Build Spec

A Symposium Studios / Marcus Vale Production
Spec author: Charlie (review draft)
Target executor: CC (Claude Code) with Codex review passes
Source of truth: this file lives in the repo root as `V2-SPEC.md`

## 0. Premise

V1 is a working RTS skeleton with strong aesthetic bones and shallow gameplay. V2 turns it into something that feels alive in the first thirty seconds and rewards a second playthrough. We are not making a different game. We are not switching engines, frameworks, or build systems. We are giving V1 the body it does not yet have.

The work is sequenced in four tiers. Tier 1 is non-negotiable and must ship. Tier 2 ships in full or not at all (an ability system without smart enemies is worse than no ability system). Tier 3 is real scope with an exit ramp. Tier 4 is polish and access; cut any item under time pressure except touch controls.

## 1. Non-goals

To prevent scope drift, V2 explicitly does NOT include:

- Fog of war or vision systems
- A* pathfinding (units continue to use direct steering plus repulsion)
- Resource gathering, base building, or production queues
- Multiplayer, networking, or persistence beyond settings and campaign progress
- WebGL, Three.js, Pixi.js, or any rendering framework
- Vue, React, Svelte, Vite, or any build step
- Procedural map generation
- Cinematic cutscenes or branching narrative
- Module split into multiple JS files (revisit in V3 if V2 ships well)

If a feature suggested mid-build does not appear in this spec, the answer is no until V3 planning.

## 2. Architecture constraints

- Single `index.html` file remains the deployable artifact
- Vanilla JS, Canvas 2D context only
- File ceiling: ~2500 lines of code total (V1 is 1182). If we approach the ceiling, refactor before adding
- No external dependencies. No CDN scripts. No npm packages
- Vercel deployment story is unchanged: `vercel deploy` from repo root, `music/` folder served as static assets
- Music asset paths stay relative: `music/medieval-fair.ogg` etc.
- All new code follows the existing style: small functions, no classes for game objects, plain object literals with shared `def()` lookups

## 3. Tier 1 — Combat Feel

The headline V2 change. Every item below ships together.

### 3.1 Projectiles

Replace instant hitscan damage with travel-time projectiles for all ranged attackers (rifle, scout, lancer, raider, skirmisher, shaman). Brute and guard remain melee.

Projectile object shape:
```
{ id, x, y, vx, vy, damage, source, target, kind, life, maxLife, trail: [] }
```

Projectile kinds:
- `bullet` (rifle): straight line, fast (520 px/s), small white dash with subtle trail
- `arrow` (scout, skirmisher): straight line, medium (380 px/s), thin shaft, slight arc on long shots
- `bolt` (lancer): straight line, fast (440 px/s), heavier shaft, brief streak
- `spear` (raider): straight line, medium (320 px/s), chunky, rotates with velocity
- `orb` (shaman): seeking-arc, slow (240 px/s), purple glow, leaves fading particles

Mechanics:
- Projectile spawns when attacker fires (replace the immediate `target.hp -= damage` in `updateCombat`)
- Projectile homes loosely on target via heading correction up to 1.5 rad/s for orb only; others fly straight
- On contact (within `target.radius + 2`): apply damage, spawn impact particle, remove projectile
- If target dies mid-flight, projectile continues to last known position then dissipates
- Off-canvas projectiles cull immediately

Acceptance: Firing a rifle at a target across the map shows a visible bullet traveling, not an instant flash.

### 3.2 Impact and death FX

Particle system with one shared particle pool (cap 400 particles, recycle).

Particle object shape:
```
{ x, y, vx, vy, life, maxLife, kind, color, size, rotation, gravity }
```

Particle kinds and triggers:
- `dust`: 3-5 puff on every footstep when unit velocity > 30 (throttle to one emission per 0.15s per unit)
- `spark`: 4-6 on projectile impact, color matches projectile kind
- `blood`: 3 dark dots on damage taken, brief gravity, fade in 0.4s (use sparingly, no gore aesthetic)
- `bone`: on death, 4-6 fragments scatter outward, gravity, settle into faint mark on ground
- `ring`: single expanding circle on death, fades over 0.5s
- `firefly`: ambient, 8-12 per stage, slow drift with sine wave, never collide

Acceptance: Killing a unit produces a visible burst (ring + bone + sparks), and corpses leave a faint dust mark for 4-6 seconds before fading. The screen does not feel empty when nothing is happening, because of fireflies.

### 3.3 Damage numbers

Floating text on each damage application.

- Spawn at target.x, target.y - radius - 6
- Rise vertically 24px over 0.7s while fading
- Color: white for normal, gold for crit (see 3.5), red for player units taking damage
- Font: 11px bold, hud font
- Cap on screen: 30. Oldest culled first.

Acceptance: Combat reads at a glance — you can see who is taking what.

### 3.4 Screen shake

Camera shake on three triggers:
- Brute attack landing: amplitude 4, duration 0.18s
- Player unit dying: amplitude 3, duration 0.15s
- Stage clear and stage defeat: amplitude 6, duration 0.4s

Implementation: track `shake = { amp, dur, t }`, apply `ctx.translate(rand(-amp, amp), rand(-amp, amp))` at the start of `render()` after fillStyle but before drawing terrain. Reset transform end of frame.

Acceptance: Big hits feel weighty without being nauseating. Test by spawning four brutes against four guards.

### 3.5 Crits

Each attack has a 12% chance to crit. Crit deals 1.6x damage and triggers a gold damage number. Sound: brief higher-pitched layer on the existing attack tone.

Acceptance: Roughly one in eight hits feels distinctly louder and shows a gold number.

### 3.6 SFX layering pass

The current procedural tones are fine but flat. For V2:

- Per-unit-kind firing sound (slight pitch and timbre variation by kind)
- Impact sound differs by projectile kind (bullet thwack, arrow thud, orb shimmer)
- Death sound differs by unit size (small unit = higher, brute = lower with longer tail)
- Footstep tick at very low gain when player units start moving (single click, throttled)
- Add reverb send for music: a single ConvolverNode with a short impulse, music routes through it at 30% wet for slight space

Acceptance: Combat has audio depth, not just on/off events. Mute toggle still kills everything.

## 4. Tier 2 — Tactical Depth

Ships in full. Each unit gets one signature ability. Enemies must use their abilities or this tier is broken.

### 4.1 Player abilities

| Unit | Ability | Cooldown | Effect |
|------|---------|----------|--------|
| Rifle | Aimed Shot | 8s | Next shot deals 2x damage, +30% range, slight wind-up animation |
| Scout | Dash | 6s | Moves 220 px instantly toward cursor on key press, brief afterimage trail |
| Guard | Brace | 10s | Takes 50% reduced damage for 4s, visual: shield icon overlay |
| Lancer | Charge | 9s | Sprints toward target at 3x speed for up to 2s; impact deals 25 bonus damage |

Activation: per-unit ability key shown in HUD when one unit kind is selected. Hotkeys Q (rifle), W (scout), E (guard), R (lancer). Or click an ability button in the selected-panel.

Cooldowns shown as a thin arc filling around the unit's selection ring.

Acceptance: Each ability changes the moment-to-moment decision. Scout dash can extract a wounded scout. Guard brace can hold a choke. Lancer charge can break a brute. Rifle aimed shot can snipe a shaman.

### 4.2 Enemy abilities

| Unit | Ability | AI trigger |
|------|---------|------------|
| Raider | (none, baseline) | — |
| Brute | Slam | When 2+ player units within 60 px: AOE knockback + 12 dmg in 50 px radius, 12s cd |
| Skirmisher | Kite | When player unit within 35 px and skirmisher hp > 30%: retreats at 1.4x speed for 1.5s, 6s cd |
| Shaman | Heal Pulse | When ally enemy below 50% hp within 120 px: heals 25 hp, green ripple FX, 7s cd. Also: at start of stage, casts Ward on nearest enemy (5 dmg reduction, 8s) |

Acceptance: Fighting a shaman feels like a priority threat. Brutes punish clumping. Skirmishers are annoying as designed. Player learns to focus shamans first.

### 4.3 Smarter enemy targeting

Replace the nearest-unit AI with a scored target selection, evaluated every 0.6s:

```
score(target) =
    100 / (1 + distance / 50)        // proximity weight
  + 60 * (1 - target.hp / target.maxHp)  // wounded weight
  + 40 if target.kind === 'shaman'   // (n/a for enemy AI but shows pattern)
  + 30 if target.kind === 'rifle'    // prioritize squishy ranged
  + 20 if target.kind === 'scout'
  - 50 if target is currently bracing guard
```

Each enemy picks the target with the highest score. Ties broken by lowest hp.

Acceptance: Enemies focus-fire the wounded scout instead of stoically chewing the guard. Guards earn their role as front line.

### 4.4 Terrain that matters

The hand-authored polygons in `stages[].polys` get a type tag:

- `forest`: ranged attacks have 25% miss chance against units inside; movement speed -10%
- `ridge` (high ground): units inside get +15% range and +10% damage on attacks fired outward
- `mire` (water/mud): movement speed -35%, attacks unaffected

Stage authoring: extend the stage config so each polygon has `{ points, type }`. Default existing polygons to `forest` so V2 ships with the existing maps working. Add one `ridge` and one `mire` per stage in a follow-up authoring pass.

Visual treatment:
- Forest: scatter 8-14 small tree silhouettes inside the polygon, dark green
- Ridge: subtle elevation contour lines and a lighter inner fill
- Mire: animated ripple texture, slightly desaturated

Acceptance: Walking the lancer onto a ridge before charging visibly increases his range. Pulling enemies through mire slows them. The map is a tool, not a backdrop.

## 5. Tier 3 — Campaign Meta

Real value, but each item below has an exit ramp if scope tightens.

### 5.1 Between-stage reinforcement choice

After each stage clear, before "Next Stage," show a choice card:

> Choose one:
> 1. Reinforcements: +2 random units of types you already command
> 2. Field Surgeon: all surviving units heal to full and gain +10 max hp
> 3. Recruit: unlock a new unit kind for next stage (sequence: stage 1 → no choice yet, stage 2 unlocks ranger or banner, stage 3 unlocks medic or sapper)

New unit kinds (locked: ranger and medic):
- `ranger`: long-range bow, low hp, can fire over forest
- `medic`: small heal pulse on cooldown

Acceptance: Two new unit kinds shipped. Choice visibly changes how stage 2-4 plays.

### 5.2 Veteran ranks

Surviving units carry a kill count between stages. At 3 kills they become Veteran (small chevron icon, +10% damage, +5% speed). At 8 kills they become Elite (+20% damage, +10% hp, gold chevron).

Persistence: on stage clear, store survivor stats in a campaign object held in memory. On full restart, reset.

Acceptance: A veteran rifle that has carried you through three stages feels like *your* unit.

### 5.3 Stage objective variants

Currently every stage is "kill all enemies." V2 keeps that as default but adds variety:

- Stage 1: Kill all (unchanged, teaches the loop)
- Stage 2: Defend the Old Tower Inn for 90 seconds (waves spawn, win condition is timer)
- Stage 3: Hold the Ford (occupy a marked zone with at least one unit for 30 cumulative seconds while fighting off enemies)
- Stage 4: Kill all + survive the Captain (mini-boss raider with 3x hp, charge ability, summons 2 raiders on death)

Acceptance: Each stage feels structurally different, not just numerically different.

## 6. Tier 4 — Access and Polish

### 6.1 Touch controls

V1 is broken on mobile despite the responsive HUD. Fix by adding pointer event handlers that work for both mouse and touch:

- Tap on unit: select (replaces mousedown + short distance)
- Tap on empty: deselect (or in select-mode: move)
- Long-press start: begin drag-select (visual hint after 150ms)
- Two-finger tap: equivalent of right-click (move/attack on enemy or terrain)
- Pinch: optional, defer to V3

Use `pointerdown`, `pointermove`, `pointerup`, `pointercancel`. Detect touch via `event.pointerType === 'touch'` and adjust hit radii by 1.5x.

Acceptance: A friend playing on an iPhone in Bali can complete stage 1.

### 6.2 Pause

P or Esc (when no modal is open) toggles pause. Show a centered "Paused" overlay with a resume button. While paused: stop `update(dt)` but continue `render()` and `requestAnimationFrame`. Music continues unless settings.muted.

### 6.3 Hotkeys and control groups

- 1, 2, 3: assign current selection to control group on Ctrl+1/2/3, recall with 1/2/3
- A: attack-move on cursor (units move toward cursor and engage anything in range along the way)
- S: stop (clear move/attack targets for selected)
- H: hold position (clear move target, ignore auto-attack movement, still fire if in range)
- Tab: cycle through unit kinds in selection
- Space: center camera on selection (n/a unless we add camera, defer)

### 6.4 Persistent campaign progress

Extend the existing `greenFordSettings` localStorage with:
```
{
  highestStageCleared: 0..4,
  totalKills: number,
  veteransPromoted: number,
  fastestCampaignSeconds: number | null
}
```

Show stats on the title card and on the Campaign Won screen.

### 6.5 Win/loss sequences

Stage clear: brief 1.2s slow-motion (dt *= 0.4), then fade-to-black, then choice card.
Defeat: same slow-mo, then a stat readout (units lost, kills earned, time held), then restart button.
Campaign Won: full credits roll using the existing Symposium Studios card aesthetic, with stat lines.

## 7. Visual Authoring Notes

The aesthetic is already strong. Hold the line:

- No bright primary colors. Stay in the ivory/olive/gold/danger-red palette
- New particle colors: derive from existing palette only (no neon)
- New ability icons: thin line glyphs, gold stroke, no fills
- Damage numbers: serif (`var(--title-font)`) for crits only, sans for normal
- Death marks on ground: 8-12% opacity, fade fully after 8 seconds, never accumulate forever
- Captain mini-boss visual: same raider silhouette, scaled 1.5x, distinct accent color (deep crimson trim)

The Marcus Vale / Symposium Studios framing stays exactly as-is. Do not redesign the credits.

## 8. Performance Budget

V1 runs ~20 units total. V2 will hit ~30 units in the captain stage, plus projectiles and particles.

Targets:
- 60 fps on mid-range mobile (iPhone 12, mid-range Android)
- Particle pool capped at 400, recycle aggressively
- Projectile pool capped at 80
- Damage number pool capped at 30
- Skip particle emission when on-screen particle count > 350
- Skip footstep particles entirely on touch devices

If frame rate drops below 50 sustained, the renderer should reduce ambient firefly count first, then cull oldest dust marks. No quality settings UI in V2.

## 9. Accessibility Notes

Cheap wins, do them:

- All ability hotkeys also have on-screen buttons in the selected-panel
- Color is never the only signal: damage numbers, icons, and text labels back up team color
- Settings toggle for "Reduce motion": disables screen shake, slow-motion, and ambient fireflies
- Settings toggle for "Larger text": scales HUD font 1.2x
- Tab key navigates HUD buttons, focus rings preserved

## 10. Acceptance Tests

Before V2 ships, manually verify:

1. Start fresh: credits roll, click to begin, stage 1 loads in under 2 seconds
2. Drag-select all player units, right-click on enemy: visible projectiles fly, enemies fall with FX
3. Activate scout dash mid-fight: scout teleport-streaks to cursor location
4. Kill a brute with a lancer charge: visible charge animation + impact + bonus damage
5. Stage 1 clear: slow-mo, fade, choice card appears with three options, picking one applies before stage 2
6. Stage 2 (defend the inn): timer visible, waves arrive, surviving 90s wins
7. Stage 4 captain: mini-boss appears, charges, on death summons two raiders
8. Pause with Esc, resume, music does not skip
9. On iPhone Safari: tap-select works, two-finger tap moves units, long-press initiates drag-select
10. Settings: reduce motion toggle visibly disables shake and slowmo
11. Win full campaign: credits roll with stat readout (units lost, total kills, time)
12. localStorage persists highest stage cleared between page reloads

If any of the above fails, V2 is not ready.

## 11. Build Sequence for CC

Recommended order. Each step ends with a working game.

1. Particle system + footstep dust + ambient fireflies (no gameplay change, immediate feel boost)
2. Projectiles for all ranged units (replaces instant hitscan, big visual change)
3. Impact sparks + death rings + damage numbers + crits
4. Screen shake + SFX layering pass
5. Touch controls (parallel-track if a different agent is picking it up)
6. Pause + hotkeys + control groups
7. Player abilities (Q/W/E/R) with HUD buttons
8. Enemy abilities + smarter targeting (must ship together with player abilities)
9. Terrain types + tagging existing polys
10. Reinforcement choice card
11. Veteran ranks
12. Stage 2 defend objective + Stage 3 hold objective + Stage 4 captain
13. Win/loss sequences + persistent progress + accessibility toggles
14. Acceptance test pass, polish, ship

After step 4, V2 already feels like a different game. After step 8, it plays like a different game. Steps 9-13 are the campaign.

## 12. Out of Scope, Logged for V3

Captured here so they stop being asked about during V2 build:

- Save/load mid-campaign
- Replays
- Difficulty selector
- Endless mode
- Procedural maps
- Map editor
- More than 4 stages
- Music selector
- Cutscenes
- Lore codex
- Module split into separate JS files
- Move to TypeScript
- WebGL renderer

## 13. Decisions Locked

1. **Tier 3 ships full:** reinforcement choice + veterans + objective variants + captain mini-boss
2. **New unit kinds: ranger and medic** (sapper and bannerman deferred to V3)
3. **Crit rate: 12%**
4. **Touch controls: in V2** (mobile is currently broken, fix is required)
5. **Name: Green Ford** (no rename; "The Old Tower Inn" subtitle continues)

This spec is build-ready. Begin with §11 step 1.
