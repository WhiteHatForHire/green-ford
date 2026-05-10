# Green Ford V2 — Ship Notes

Checkpoint after Steps 1–4. This is the mandatory pause before continuing.

## What shipped (Steps 1–4)

### Step 1 — Particle system
- 400-slot recycling particle pool (`PARTICLE_CAP`)
- Footstep dust (3–5 puffs, throttled 0.15s/unit, speed >30 threshold)
- Touch device skips dust (`pointer: coarse` — not `maxTouchPoints`, which
  Chromium reports even on desktop)
- 8–12 ambient fireflies per stage, sine-wave drift

### Step 2 — Projectiles
- All ranged units fire travel-time projectiles (no more instant hitscan)
- Five visual kinds: bullet (520px/s), arrow (380px/s), bolt (440px/s),
  spear (320px/s), orb (240px/s, homes at 1.5rad/s)
- Orb leaves fading purple dust trail
- Guard and Brute remain melee (instant)
- Pool capped at 80, dead entries spliced immediately

### Step 3 — Impact FX, death FX, damage numbers, crits
- Spark burst (4–6) on projectile impact, color-coded by kind
- Blood dots (3) on any damage hit with gravity
- Death: expanding ring + 4–6 bone fragments scatter and settle over 4–6s
- Floating damage numbers: ivory (normal), gold serif (crit), danger-red
  (player taking damage). Rise 24px over 0.7s. Cap 30.
- 12% crit chance → 1.6× damage, gold number, two-tone high pitch sound

### Step 4 — Screen shake + SFX
- Screen shake: brute melee amp=4 0.18s, player death amp=3 0.15s,
  stage clear/defeat amp=6 0.4s
- Per-unit-kind fire sounds (8 variants)
- Per-projectile-kind impact sounds (4 variants)
- Per-unit-size death sounds (brute = very low, scout/skirmisher = high,
  others = default)
- Footstep tick (gain 0.012, throttled with dust, player units only)
- Music reverb: ConvolverNode with 0.7s synthetic impulse at 30% wet.
  `bgMusic` is now routed through `MediaElementAudioSourceNode`; track
  switching mutates `.src` in place.

## Current line count
1496 / 2500 ceiling

## Known issues / tuning notes
- The headless preview rAF does not fire; all verification done via manual
  `update()` calls in eval. Needs a real browser test for audio and visual
  feel before proceeding to Steps 5–8.
- Music reverb uses `createMediaElementSource` — cannot be called twice on
  the same element. `startAudio` is guarded by `if (!audioCtx)` so this is
  safe, but worth noting.
- Footstep tick fires only for player units. Enemy footsteps are silent
  (spec says footstep is for player units).

## Next steps (Steps 5–13 per V2-SPEC §11)
5. Touch controls
6. Pause + hotkeys + control groups
7. Player abilities (Q/W/E/R)
8. Enemy abilities + smarter targeting
9. Terrain types
10. Reinforcement choice card
11. Veteran ranks
12. Stage objective variants + captain
13. Win/loss sequences + persistent progress + accessibility
