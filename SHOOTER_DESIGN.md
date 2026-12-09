# SILTLINE: Game Design Document

> **Working title.** "Siltline" is temporary: silt (the ruined, earthy world) meets line (signal, circuitry, the route you travel).
> **Status:** living spec, revision 2. Expect it to be changed, inspected and extended.

---

## 0. Intent and quality bar

This is meant to be **a serious, high-quality game, not a web mini-game.** It should not look or play like the casual browser games found on portal sites. In practice that means:

- **Weight over twitch.** Movement has mass. Weapons kick. Reloads take real time and are dangerous to do in the open.
- **Space and pacing.** There are quiet stretches of travel and tension between fights. It is not one constant arena.
- **Authored world.** Places have history: ruins, half-rebuilt structures, landmarks you can see from far away and then reach.
- **Restraint.** No confetti, no pop-up score numbers by default, no rainbow rarity cards, no "+100!" spam.
- **Honest about scope.** I will be building this without an art team. It will use procedural and modular geometry, so its quality has to come from art direction, lighting, animation weight, sound and game feel, not from asset volume. A *clean, cohesive, grounded* look is achievable. A *photoreal* look is not, and I won't pretend otherwise.

**What it should not feel like:** a tiny screen, static camera, wave counter as the main goal, a pick-a-card menu every 45 seconds, or glowing UI on everything.

---

## 1. Pitch

You are a **dark-metal humanoid droid** crossing a broken frontier. The land is half ancient (sand, clay and collapsed stone towns) and half invaded by the future (neon-ribbed towers, signal pylons, and alloy patches grafted onto old walls). Your job is to reach a series of fortified **Sites** in the distance. Getting there means sneaking, scavenging and fighting through a wilderness patrolled by **white-metal droids**. Arriving means holding open ground against escalating assaults and a guardian.

**Pillars**
1. **The journey matters.** The distant goal is always visible, and how you get there (quietly or loudly) changes what happens next.
2. **Heavy, physical combat.** Blast weapons, recoil, deliberate reloads with the droid's hands visibly at work.
3. **A world in two layers.** Ruin and future are fused, not merely placed side by side.
4. **Quiet interface.** Information lives on the droid and the weapon wherever possible.

---

## 2. Camera and perspective

**Third-person, over the shoulder.**
- The droid is always on screen, which keeps the protagonist's design central.
- The camera tightens slightly during reloads so the **hands and the weapon action are clearly visible.**
- Aiming down sights zooms the shoulder view rather than switching to first person.
- On mobile, the camera sits slightly higher and further back for readability (see §10).

(Rejected: top-down, which reads as a mini-game and hides the hands. Rejected: first person, which hides the droid we want to show.)

---

## 3. Structure: Expeditions

A run is an **Expedition** made of **3–4 Legs**. Each Leg has three phases.

```
┌──────────── LEG ─────────────────────────────────────────────────┐
│ 1. CROSSING   →   2. THE SITE (hold)   →   3. GUARDIAN          │
│ travel + stealth   open ground, waves      boss encounter        │
│ sparse encounters  fortify, survive        unlocks next Leg      │
└──────────────────────────────────────────────────────────────────┘
```

### 3.1 Crossing (≈ 6–10 min)
- Semi-open terrain between you and the Site, which is **always visible on the horizon** (a tall tower, glowing antenna or smoke column) and works as a natural compass. No minimap.
- **Sparse encounters:** patrol pairs, a sniper on a ridge, a scavenger pack, a dormant sentry. Each one is avoidable, ambushable or fightable.
- **Scavenging:** ammo caches, parts and weapon frames in ruins. Exploring off-route rewards you but costs time and risk.
- **Alert system (core mechanic):**
  - Enemies have vision cones and hearing. Blast weapons are **loud**, and noise travels.
  - Each detection or loud fight raises a hidden-but-hinted **Alert level** for the Leg.
  - At high Alert, the Site **sends an assault column out to meet you** early, in open terrain and without fortifications. This is the "stormed prematurely" case.
  - At low Alert, you arrive undetected and get **setup time** at the Site.
- Hint, not meter: a distant siren, more patrols, and searchlights sweeping from the Site tell you when Alert is rising.

### 3.2 The Site (≈ 5–8 min)
- An open space: a ruined plaza, quarry, dam or crash zone. Larger and more open than the Crossing.
- **Setup window** (if you arrived quietly): place salvaged barricades, prime explosive charges, pick an elevated position.
- **Traditional waves**, 3–5 escalating assaults. Enemies arrive from logical directions such as dropships, tunnels and over walls.
- Mid-hold **objectives** vary each Leg: keep an uplink alive, repair a lift, or hold two points.

### 3.3 Guardian
- A boss tied to the Site's identity, fought in a reshaped part of the arena.
- Defeating it opens the path to the next Leg, so the horizon landmark changes.

### 3.4 Between Legs
- A short **Workbench** scene in a sheltered ruin. The droid physically installs parts (animated), and you choose modifications from what you actually found.
- No random card draft. Progression comes from **what you scavenged + what you chose to carry.**

---

## 4. The droids (art and characters)

All humanoid droids are **quite humanoid in proportion and movement** (human silhouette, human gait and gestures) but **clearly robotic in detail**: panel seams, exposed joints, pistons at the elbows and knees, cable bundles at the neck, segmented fingers.

**Material rule:** bodies are **monochrome metal**. Neon appears **only as details** on the head (visor slit, sensor dots) and body (seam lines, core light in the chest, joint rings).

| | Protagonist | Enemies |
|---|---|---|
| Metal | **Very dark gray**, near-graphite, with satin finish and worn edges showing lighter steel | **White** metal: clean, enameled, with occasional dust and scorch marks |
| Neon | One accent color (provisionally **amber**) at the visor, chest core and spine seam | Enemy accent (provisionally **cold cyan**). Elites shift to **red**. |
| Body language | Grounded, deliberate, slightly worn | Precise, synchronized, uncanny |

The neon doubles as information (see §9). For example, the protagonist's seam lights flicker when damaged.

### Enemy roster (white droids)
| Enemy | Role | Counterplay |
|---|---|---|
| **Warden** | Standard rifleman, moves in pairs, flanks | Use cover, break the pair |
| **Breacher** | Heavy, front plating, shotgun, advances steadily | Flank, or stagger with explosives |
| **Spotter** | Light, fast, no weapon, raises Alert if not stopped | Kill quietly or break line of sight |
| **Sentinel** | Long-range marksman on high ground, laser-sight *tell* (sight line only, not a laser weapon) | Approach through cover, use smoke |
| **Hound** | Quadruped scout unit, hunts by sound | Stay quiet, or kill fast |
| **Mortar Frame** | Indirect blast fire, Site waves only | Prioritize it, move constantly |

**Guardians** (first ideas): *The Foreman*, a huge construction frame that re-shapes the Site's ruins mid-fight. *Choir*, three synchronized white droids that share one health pool. *The Grafted*, an enemy half fused with the old stone of the arena.

---

## 5. Weapons: blast-based, no lasers

All weapons fire **physical projectiles or explosive payloads**. There are no beams, lasers or energy rays. The neon world is *architectural*, not *ballistic*.

| Weapon | Description | Reload character |
|---|---|---|
| **Slug Rifle** | Default. Heavy single slugs, strong recoil, 8-round box | Hand rips out the box, slaps in a new one, racks the bolt |
| **Breach Shotgun** | Pump-action, wide blast, staggers | Shells loaded one at a time by hand; can interrupt to fire |
| **Rivet Cannon** | Semi-auto, big punches, pins light enemies to walls | Drum swap with a two-hand twist-lock |
| **Shell Launcher** | Break-action grenade launcher, 1 round | Snap open, eject a smoking casing, thumb in a shell, slam shut |
| **Charge Hammer** | Close-range concussive blast, heavy stagger | Hand pulls a spent cell out (it hisses), pushes a new one in |
| **Thrown charges** | Frag, smoke, shaped-charge | Pulled from a hip rack by hand |

### Reload philosophy
- **Heavy and readable.** Each reload is a 3–5 beat animation with clear **mechanical stages**: release, remove, insert, seat, chamber.
- **The hand is the star.** The camera tightens and the off-hand is fully visible and articulated: fingers grip, the wrist turns, a piston flexes.
- **Physical consequences.** Dropped magazines stay on the ground. Casings bounce. Each stage has its own sound.
- **Tactical risk.** Movement slows during reloads. You can cancel early, but you lose the round in the chamber or the drum progress.
- **No auto-reload pop-up.** You see an empty mag because the weapon's ammo readout goes dark and the slide locks.

### Feel
Recoil is felt in the **camera and the droid's arms and shoulder**. Muzzle blast, dust kick-up, debris from hit surfaces, and enemy stagger with plating shards tell you about hits more than numbers do.

---

## 6. World and environment art

### The fusion
- **Ground:** ruined, rocky crust: cracked earth plates, rubble, dry riverbeds, dust. Natural, desaturated, and weathered.
- **Old structures:** **leveled, dissolving buildings** that grade from **sandstone → clay → dingy, faded plaster**. Collapsed roofs, broken arches, half-height walls, eroded edges.
- **Future structures:** **neon-ribbed walls and towers**: dark alloy panels with strips of light, signal pylons, cable bridges, sealed doors.
- **The graft (signature motif):** old ruins **partly repaired or replaced with future material**, for example a clay wall whose missing section has been filled with a glowing alloy plate, or a stone arch held up by a metal brace with light seams.

### Palette and lighting
- Roughly **75% earth** (ochre, umber, dusty gray, bleached sand), **20% dark alloy**, **5% neon**. Neon is a seasoning, not the meal.
- Hazy sunlight by day, with dust in the air and long shadows. Neon becomes dominant only at dusk and night Legs and inside Sites.
- Each Leg shifts the time of day and the mix of future and ruin, getting more future-heavy as you approach the source.

---

## 7. Progression

- **Within an Expedition:** weapons and frames found in the world, plus mod parts (barrel, stock, magazine, chassis plates) installed at the Workbench. Limited carry slots force trade-offs.
- **Droid upgrades:** chassis modules found as rare loot: quieter footfalls (stealth), heavier plating (survival), faster hands (reload speed).
- **Across Expeditions (light meta):** unlocks *options*, such as new starting kits, weapon frames that can appear and new Expedition routes. **No raw stat grind.**

---

## 8. Movement

- Walk, sprint, crouch (quieter, smaller), vault over low walls, slide out of a sprint, and **cover** (contextual: crouch next to a wall to hug it).
- **Thruster hop:** a short, heavy burst to cross gaps or dodge. It is loud and has a cooldown. It's a dodge, not a dash spam.
- Footsteps vary by surface (stone, metal, sand), which affects noise.

---

## 9. UI: minimal, not "polished-by-default"

Rules:
1. **Diegetic first.** Ammo count is a small readout **on the weapon**. Health is shown by the **droid's seam lights** (steady → flickering → partly dead) plus visible chassis damage.
2. **What remains on the HUD:** a tiny crosshair, a thin compass tick toward the Site landmark (fades when it's in view), and a small reticle for throwables when held. That's it.
3. **No:** glowing panel frames, gradient cards, glass blur, drop shadows on everything, bouncing numbers, "EPIC!" text, rarity rainbows, or decorative icons.
4. **Type:** one plain, condensed sans-serif. Off-white on dark. Text appears only when needed, then leaves.
5. **Menus:** flat and text-driven, on a still of the world. The Workbench is a 3D scene, not a menu screen.
6. **Damage feedback:** directional hit marks and audio, but no damage numbers by default (accessibility option to enable).

---

## 10. Mobile support (first-class, not an afterthought)

- **Same game, same content** on phone, tablet and desktop. No "lite" version.
- **Controls**
  - Left side: floating virtual stick to move. Push to the edge to sprint.
  - Right side: drag to look and aim. Fire button sized and placed for the thumb. Aim and reload buttons near it.
  - Contextual buttons appear only when relevant (vault, cover, pick up) to keep the screen clean.
  - Optional gyro aiming. Configurable aim assist (snap-slow on mobile, off by default on desktop).
  - Every button is movable and resizable in settings.
- **Layout:** landscape, with safe-area insets respected (notches, home bar). Text and touch targets are at least 44pt.
- **Performance tiers:** auto-detect plus a manual switch. Low tier: reduced draw distance, simpler shadows, fewer particles, render scale 0.7. Target **60 fps on recent phones and 30 fps stable on older ones.**
- **Session-friendly:** autosave at Leg phase boundaries and resume after the app is backgrounded.
- **Controllers:** gamepad support on every platform.

---

## 11. Audio

- Weapons are layered: a mechanical click, the blast, a tail reverb based on the surroundings (open desert vs. stone ruins).
- **Reload foley** carries the weight: metal scrape, a heavy seat clunk, servo whine from the droid's wrist.
- Ambient wind, creaking metal and distant hum from future structures. Music stays sparse during the Crossing and builds at the Site and the Guardian.
- Enemy droids have a distinct synthetic chatter, which is also a stealth cue.

---

## 12. Technical plan

| Area | Choice | Why |
|---|---|---|
| Engine | **Three.js (WebGL2) + TypeScript + Vite** | Runs on desktop and mobile browsers. Fully buildable here. Can be wrapped as an app later (Capacitor). |
| Physics | **Rapier (WASM)** | Character controller, projectiles, debris |
| Art | **Procedural and modular geometry** built in code: kitbashed droid parts, modular ruin pieces, graft overlays | No external assets needed, and the style stays consistent |
| Animation | Procedural rigs plus hand-keyed clips for reloads; IK for the hands on weapons | Reload weight depends on authored keys, not tweens |
| Rendering | PBR materials, emissive neon with a selective bloom pass, fog and dust volumes, baked AO for ruins | Sells the ruin–future contrast cheaply |
| Audio | Web Audio with synthesized and processed foley layers | No external files needed |
| AI | Perception (vision cones, hearing radius), behavior trees, squad coordination, Alert director per Leg | Stealth must be readable and fair |
| Persistence | IndexedDB saves | Resume between sessions |

Target: 60 fps desktop and 30–60 fps mobile, with a draw-call budget enforced from the start.

### Build milestones (revised)
1. **Vertical slice of feel:** the dark droid with full movement, the Slug Rifle with a complete heavy reload and visible hand, 2 Wardens, one ruin plus graft test scene, and touch controls working.
2. **Crossing:** terrain chunk, landmark Site visible on the horizon, stealth perception, Alert system with early assault.
3. **Site:** open arena, setup window, wave director, one Guardian.
4. **Expedition loop:** 3 Legs, Workbench scene, scavenging and mods.
5. **Content and polish:** full weapon and enemy roster, audio pass, lighting and time of day, mobile performance tiers.
6. **Meta and options:** unlocks, accessibility, control remapping, settings.

---

## 13. Success criteria

- Someone watching over your shoulder **does not think "browser game."**
- A reload, with sound off, still *looks* heavy.
- Stealth failures feel like the player's fault, and the early assault feels like a consequence, not a punishment out of nowhere.
- On a phone, a full Leg is comfortably playable without a controller.
- Ruin and future read as **one world** in any screenshot.

---

## Changelog
- **r2:** Renamed from "Vector Drift" to the working title "Siltline". Replaced laser weapons with blast-based ones and added heavy reloads with a visible hand. Switched to a third-person camera. Replaced pure waves with Expeditions made of Legs (Crossing with stealth and Alert, then Site waves, then Guardian). Redefined the art as a ruin and neon fusion with a graft motif. Specified humanoid droids (dark protagonist, white enemies, monochrome metal with neon details). Moved to a minimal, diegetic UI. Made mobile first-class. Added an explicit quality bar against a mini-game feel. Moved the tech from Canvas 2D to Three.js with Rapier.
- **r1:** Initial top-down neon arena shooter concept.
