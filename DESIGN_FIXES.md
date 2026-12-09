# Siltline: How to Address the Design Flaws

This follows on from `DESIGN_FLAWS_ANALYSIS.md`. **Out of scope:** mobile support (still undecided) and procedural graphics (being replaced with authored 3D models). Each section below proposes concrete changes to `SHOOTER_DESIGN.md`.

---

## 1. Scope and animation

Switching to 3D models removes most of the art risk. **Animation is now the main bottleneck**, so the pipeline should be planned around it.

- **Author everything in a DCC tool (such as Blender), not in code.** Rig one humanoid skeleton and share it between the protagonist and every humanoid enemy. That gives you one rig, one set of locomotion clips, and per-character variation through the mesh and materials.
- **Use mocap or library locomotion as the base**, then add a "robotic" layer on top: a slight stiffness, piston follow-through and servo settle. Human gait plus mechanical secondary motion is cheaper and more convincing than hand-keying a human walk.
- **Hand-key only the reloads.** They are the one place where authored animation is the selling point. Keep the scope to **one reload per weapon**.
- **Make the droids slightly less human where it saves work.** A head that tracks on servos and hands that snap between grip poses look intentional on a robot and hide imperfect animation.
- **Cut the content plan for the first full version:**

| Area | r2 | Proposed v1 |
|---|---|---|
| Legs per Expedition | 3–4 | 3 |
| Enemies | 6 | 4 (Warden, Breacher, Spotter, Hound) |
| Guardians | 3 | 1 (The Foreman; the others come later) |
| Weapons | 5 + throwables | 3 (Slug Rifle, Breach Shotgun, Shell Launcher) + frag/smoke |
| Movement | + slide, thruster, cover | Keep the thruster hop and vault. Cover only as crouch-behind (no snap-to-cover system). |

## 2. Tech stack and audio

With mobile undecided and real 3D assets in the picture, the main reasons for choosing the browser are gone.

- **Move to a native engine.** Godot 4 (free, lightweight, GDScript or C#) or Unity/Unreal if you already know one. You get an animation state machine, IK, navmesh, audio buses, an asset import pipeline and profiling without building them yourself. Of all the changes here, this one most improves the chance of meeting "doesn't feel like a browser game".
- If you stay with Three.js, keep it as a desktop-only target and plan to package it (for example with Electron) so it runs outside a browser tab.
- **Audio:** drop the "synthesized only" rule. Use **recorded or licensed foley** for reloads and weapon blasts (sample libraries, or your own recordings of real metal objects), and layer and process those samples. Keep synthesis for droid chatter and ambient hum, where a synthetic sound suits the subject.
- **Budget for debris:** cap persistent magazines and casings (for example, the last 30 stay and the oldest fade out).

## 3. Stealth tools

Give the player a real way to play quietly:

- **Silent takedown:** approach unaware enemies from behind and press a button. The droid's hand does it (a grab, then a pull of the neck cable bundle), reusing the reload hand rig. This also gives "Kill quietly" for the Spotter a real meaning.
- **One quiet option:** a **Baffle** barrel mod at the Workbench that cuts a weapon's noise radius but reduces damage or magazine size.
- **Thrown distractions:** throwing a spent magazine or a rock creates a noise somewhere else. This also makes the "magazines stay on the ground" detail useful.
- **Noise readout without a meter:** the droid's own seam lights pulse faintly with the noise it makes, and footsteps play louder in the mix on loud surfaces. That way the player can learn how much noise they make.

## 4. Alert system and the death spiral

- **Discrete, readable steps** (three tiers instead of a hidden continuous value), each with one clear world cue:
  1. **Calm:** the Site's searchlights are off.
  2. **Searching:** a distant siren plays once, searchlights start sweeping, and patrols double.
  3. **Hunted:** the searchlights turn red, then the assault column is sent.
- **The early assault takes the place of part of the hold.** Each enemy squad you beat in the column removes one Site wave. Noisy players fight in a worse position, but they fight *less* at the Site.
- **The column drops supplies** (ammo, charges). A loud approach then still keeps the player stocked.
- **Alert decays** after a period without being seen. Players can recover from a mistake by retreating and hiding.

## 5. Reloads

- **Camera:** move the camera in only when no enemy is aware of the player, or offer it as a setting. During combat the camera stays wide, and the hand animation must read from the normal distance.
- **Magazine sizes:** aim for one reload per engagement, not three. For example, raise the Slug Rifle to 10–12 rounds. The Shell Launcher keeps 1 round but carries more spare shells.
- **Change "faster hands" into changes of form rather than speed:** for example, a drum magazine (bigger, with a slower two-hand reload) or a stripper clip for the shotgun (loads 4 shells at once, but can't be interrupted). Every upgrade is then a *different* reload animation, which keeps reloads central.
- **Tactical reload versus empty reload:** reloading with rounds still in the chamber skips the "rack" beat. That rewards players who manage their ammo and shortens the most frequent reload.

## 6. Readability

- **Enemy contrast:** give the white enemies a darker underlayer (black joints, a dark visor band), and use a thin rim light or a slight atmospheric darkening around characters. With authored materials and lighting this is a shader setting, not a redesign.
- **Day Legs:** keep the sand slightly warmer and darker than enemy white, and check screenshots in grayscale, which is a cheap test.
- **Protagonist at night:** lift the edge wear and the amber spine seam to stay visible against dark alloy.
- **Elites:** mark them by **shape** (an extra antenna, a shoulder plate or a split visor) as well as red, so players who confuse red and amber still see them.
- **Health and ammo:** keep them diegetic, but make the seam lights clearly visible from behind (on the spine and shoulders). Add one optional HUD fallback in the accessibility settings.

## 7. Core loop and progression gaps

- **Death model (recommended):** a death **restarts the current Leg phase** with the gear you had at the start of that phase. After 3 deaths in one Expedition, the run ends and you keep any meta unlocks. Long runs then stay safe from losing everything, and deaths still matter.
- **Variety between Legs:** vary *one* structural element on each Leg, for example:
  - Leg 1 has the standard structure.
  - On Leg 2 the Site is mobile, and you defend a moving lift or train.
  - On Leg 3 the Crossing is at night, Hounds are more common, and the searchlights matter more.
- **Comparing loot without a UI:** at the Workbench, compare a part by **holding it next to the installed one**, with one short text line on the differences ("+2 rounds, louder"). Show it only on request.
- **Carry slots:** define 2 weapons + 1 sidearm slot + 4 mod parts carried. Anything else must be installed or dropped.
- **Navigation:** add **secondary landmarks** (a smoking wreck, a toppled pylon) between the start and the Site, and leave a faint trail where the droid has walked, so off-route scavenging always has a way back.

## 8. Process and validation

- **Milestone 1 go/no-go gate.** Before building the Crossing, test with 5 people:
  - Do they call the reload "heavy" without prompting?
  - Can they say in one sentence what the game is?
  - Does it hold the frame-rate target on your minimum-spec machine?
  If not, change the feel before adding content.
- **Measurable success criteria:**
  - At least 4/5 testers say a stealth failure was "my fault".
  - Grayscale screenshots: every enemy is identifiable within 1 second.
  - Frame time stays within budget on the minimum-spec machine during the heaviest wave.
- **Split milestone 5** into an enemy and weapon roster pass, an audio pass, a lighting and time-of-day pass, and a final polish pass, each with its own playtest.
- **Write the missing sections:** a short narrative frame (*why* the droid is crossing; one paragraph is enough), difficulty options, and per-scene budgets (maximum active enemies and maximum active physics bodies).

---

## Priority order

1. Choose the engine and the animation pipeline (§1–2). Everything else depends on these.
2. Build the milestone 1 slice with the revised reload rules (§5) and the readability rules (§6) applied from the start.
3. Add the stealth tools and the tiered Alert (§3–4) in the Crossing milestone.
4. Decide the death model and carry rules (§7) before building the Expedition loop.
