# VECTOR DRIFT — Game Design Document

**A modern, browser-playable top-down arena shooter that I can build end-to-end in one HTML file (Canvas 2D + Web Audio, no external assets).**

---

## 1. Pitch
You pilot a nimble combat drone inside a collapsing neon data-core. Waves of hostile programs flood in. Survive, chain kills, and pick upgrades between waves. Fast, readable, juicy: a 15-minute run you want to replay right away.

**Pillars**
1. **Movement is the main skill.** Dashing through bullets beats tanking them.
2. **Every shot feels good.** Screen shake, hit-stop, particles and punchy synth sound.
3. **Builds, not grind.** Each run is shaped by roguelite upgrade choices; nothing carries over except unlocks.

## 2. Core loop
```
Wave (45–60s combat) → Upgrade draft (pick 1 of 3) → Next wave (harder)
Every 5th wave → Boss → Run ends on death or after Wave 20 (victory)
```

## 3. Controls
| Input | Action |
|---|---|
| WASD | Move (8-direction, with acceleration and friction) |
| Mouse aim + LMB (hold) | Fire primary weapon |
| Space / Shift | Dash: 0.15s of invulnerability, 1.2s cooldown |
| RMB / E | Overdrive: charged screen-clear pulse (fills from kill combos) |
| Esc | Pause |
| Gamepad | Twin-stick: left moves, right aims, RT fires, LB dashes |

## 4. Player
- **HP:** 5 shield pips. Taking a hit costs 1 pip and gives 1s of i-frames.
- **Base weapon:** Pulse Blaster, 8 shots/s, light spread.
- **Combo meter:** kills within 1.5s of each other build a multiplier (x1 to x8) that boosts score and Overdrive charge. Getting hit resets it.

## 5. Weapons (swap via drops; one equipped at a time)
| Weapon | Feel |
|---|---|
| Pulse Blaster | Reliable default |
| Scatter Array | Shotgun: 7 pellets, strong knockback |
| Rail Lance | Charge shot that pierces every enemy in a line |
| Swarm Pod | Slow homing micro-missiles |
| Arc Coil | Short-range chain lightning that jumps between 4 targets |

## 6. Enemies
| Enemy | Behavior | Counterplay |
|---|---|---|
| **Mite** | Swarms straight at you | Spread weapons |
| **Lancer** | Telegraphs with a line, then charges | Sidestep or dash |
| **Turret Node** | Stationary, fires radial bullet rings | Find the gaps and close in |
| **Splitter** | Splits into 3 Mites on death | Kill it away from the crowd |
| **Warden** | Front shield, only hittable from behind | Dash past and flank |
| **Phantom** | Blinks near you, fires a 3-shot burst | Keep moving |

**Bosses (waves 5/10/15/20):** Hydra Core (rotating bullet-hell arms), The Architect (rebuilds arena walls), Echo (copies your last 5 seconds of movement as attacks), Null Heart (all phases combined).

## 7. Upgrades (draft 1 of 3 after each wave)
- **Stat:** +fire rate, +damage, +move speed, +1 shield pip
- **Modifier:** bullets ricochet, pierce, explode, or freeze
- **Dash:** leaves a damaging trail, gains a 2nd charge, or reloads on kill
- **Synergy cards** (rare): e.g. *Static Bloom*, where freeze plus Arc Coil makes frozen enemies shatter into chain lightning

Rarity: Common / Rare / Prototype. Each wave increases the odds of rarer cards.

## 8. Arena and progression
- A single 1600×1000 arena with a scrolling camera. Destructible cover blocks get rearranged every 5 waves.
- Difficulty director: spawn budget = `10 + wave * 6`, spent on enemy point costs, with elite variants (glowing, 2x HP) from wave 8.
- **Meta:** score unlocks new starting weapons and cosmetic drone colors, saved in localStorage.

## 9. Look and sound
- **Visual:** dark background with neon vector shapes, additive glow (`globalCompositeOperation='lighter'`), chromatic flash on hits, CRT-style vignette. Colors: player cyan, enemies magenta/orange, pickups lime.
- **Juice:** 40ms hit-stop on kills, trauma-based screen shake, particle bursts, damage numbers, slow motion on boss death.
- **Audio:** procedural Web Audio synth SFX (oscillators plus noise bursts) and a generated driving bassline whose intensity follows the combo meter.

## 10. UI
Top-left: shield pips and combo. Top-right: score and wave. Bottom: Overdrive bar and dash cooldown ring. Upgrade drafts appear as 3 large cards. Death screen shows run stats, build summary and a one-press restart.

## 11. Technical plan
- **Stack:** one `index.html` with vanilla JS and Canvas 2D. No dependencies.
- **Architecture:** fixed-timestep update (60 Hz) with interpolated render, entity arrays with object pooling for bullets and particles, a spatial hash grid for collisions.
- **Performance target:** 60 fps with 500 bullets and 150 enemies on a mid-range laptop.

**Build milestones**
1. Movement, aiming, shooting, Mites, collisions *(playable core)*
2. All enemies, wave director, HP and death screen
3. Upgrade draft system and weapons
4. Bosses
5. Juice pass: particles, shake, audio, polish
6. Meta unlocks, gamepad support, settings

## 12. Success criteria
- A new player understands the game within 10 seconds, without a tutorial.
- Deaths feel fair: every attack is telegraphed.
- Two runs with different upgrade picks play noticeably differently.
