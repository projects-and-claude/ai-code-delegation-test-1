# Siltline (r2): Design Flaws Analysis

Review of `SHOOTER_DESIGN.md` (revision 2). The issues are ordered by severity: the ones at the top could sink the project, and the ones at the bottom are gaps to fill.

---

## 1. Critical: scope contradicts the "honest about scope" promise

§0 says the game will be built **without an art team**. The feature list still describes a mid-budget studio game:

- A third-person shooter with a cover system, vaulting, sliding and a thruster hop
- Stealth AI with vision cones, hearing, squads, behavior trees and an Alert director
- Five weapons, each with a multi-stage hand-keyed reload, plus hand IK
- Six enemy types, three bosses with unique mechanics (one reshapes the arena mid-fight), and wave defense with fortification
- A 3D Workbench scene with animated part installation
- Full feature parity on mobile, with remappable and resizable touch controls, gyro and aim assist

**The hardest part is humanoid animation.** The design wants a "human gait and gestures" and an articulated hand that is "the star", built from procedural geometry with keyframes authored in code. Natural humanoid motion is normally the product of motion capture or a skilled animator using DCC tools. This is the area where a solo developer working in code is weakest, and the design puts it at the center of two pillars (the protagonist on screen at all times, and the reloads).

**Fix:** pick one pillar to carry the visual quality. Either make the droids less humanoid (stiffer, mechanical gaits that suit procedural animation), or budget for licensed or mocap animation. Cut the roster to 3 enemies and 1 Guardian until the slice proves the pipeline.

## 2. Critical: the tech stack works against the stated goal

- **The first success criterion is "doesn't think browser game", but the engine is Three.js in a browser.** That can be done, but browser limits (iOS Safari memory caps and tab kills, no reliable WASM threads without cross-origin isolation, audio-unlock quirks, and shader-compile hitches) are exactly what make browser games *feel* like browser games.
- **The mobile performance target is unrealistic for this feature set.** A selective bloom pass, fog and dust volumes, PBR, Rapier physics, persistent debris ("dropped magazines stay on the ground", bouncing casings) and squad AI, all at 60 fps in mobile WebGL2, on procedural meshes that are hard to optimize or LOD.
- **Synthesized foley clashes with the "weight" pillar.** §11 rests the game's weight on reload sound ("metal scrape, heavy seat clunk"). Procedurally synthesized metal foley usually sounds thin. Here, recorded or licensed samples matter more than anywhere else, and the plan explicitly rules them out.

**Fix:** treat the browser as a prototyping target and keep a native wrapper or engine as an open option. Allow licensed sound libraries. Set a debris lifetime cap. Profile on a low-end phone in milestone 1, not milestone 5.

## 3. Major: the stealth system gives the player no stealth tools

- Every weapon is a **loud** blast weapon, and loudness raises Alert. There is no melee takedown, no suppressed option and no quiet weapon.
- The Spotter's counterplay is "kill quietly", but nothing in the kit can do that.
- The Hound "hunts by sound" and the thruster hop is loud. Footstep noise depends on surface, but the player cannot see their own noise (because of the no-meter rule).

So the Crossing is really about avoidance, and the "ambushable" option in §3.1 always costs Alert.

**Fix:** add a silent takedown (a melee or grapple, animated with the same hand rig), and one quiet weapon or a silencing mod at the Workbench.

## 4. Major: the Alert consequence can become a death spiral

At high Alert, an assault column meets you **in open terrain without fortifications**. The players who triggered it are usually the ones already struggling: they spent ammo fighting loudly and missed scavenging. They then face a harder fight with fewer resources.

The design also leaves questions open:
- After the early assault, does the Site hold still happen? Is the column *instead of* or *in addition to* the waves?
- Is the "hidden-but-hinted" Alert level consistent with the success criterion that "failures feel like the player's fault"? Hidden thresholds are a common source of perceived unfairness.

**Fix:** make the early assault *replace* part of the Site waves (trading position for time), and let it drop salvage. Give one diegetic Alert readout, such as the siren pitch or the colour of the Site's searchlight, with clear discrete steps.

## 5. Major: reloads are designed to impress once, but they repeat hundreds of times

- The camera **tightens during reloads**, which reduces situational awareness at the most dangerous moment in a third-person shooter.
- 3–5 beat reloads on an **8-round** default rifle, a **1-round** launcher and a one-shell-at-a-time shotgun mean frequent, long reloads. Across a 60–90 minute Expedition, the signature moment can become friction.
- The "faster hands" upgrade (§7) shortens the feature the game is built around, so the progression undercuts the pillar.

**Fix:** make the camera tighten only out of combat or as an option. Size magazines to reload about once per engagement. Make mods change *how* a reload works (for example a drum versus a box) rather than just speed it up.

## 6. Major: readability and the art direction pull against each other

- **White enemies against bleached sand, dusty gray and plaster** (75% of the palette) give the lowest-contrast silhouettes possible during day Legs. This is the most important visual read in a shooter.
- **A graphite protagonist on dark alloy** at night or inside Sites has the same problem.
- **Health shown as seam lights** is on the droid's back in third person. It is small on a phone screen and may be covered by muzzle flash or bloom.
- **Ammo on the weapon** is tiny on mobile, and the same §10 asks for text of at least 44pt.
- Neon is budgeted at about 5% of the frame yet has to carry the protagonist's state, the enemy identity, elite status (red, which some players confuse with amber) and architecture.

**Fix:** rim lighting or an atmospheric silhouette pass on enemies, and a colour-blind-safe elite marker based on shape (for example an extra visor element), not hue. Show the diegetic readouts larger or mirror them on the HUD on small screens, as an option.

## 7. Major: mobile is "first-class", but the control and session design is not built for it

- **Verbs:** move, sprint, look, aim, fire, reload, reload-cancel, crouch, cover, vault, slide, thruster, throw (3 types), switch weapon and pick up. That is too many for two thumbs in a precision game. Contextual buttons help, but they conflict with "every button is movable" (a layout that changes cannot also be user-arranged).
- **Session length:** a Leg is about 15–25 minutes. Autosave only happens at phase boundaries, so an interruption can lose up to 10 minutes of Crossing.
- **Deliberate weapon pacing combined with touch aiming** works better with strong aim assist, but aim assist changes the difficulty curve between platforms, so the "same game" promise means balancing twice.

**Fix:** add autosave checkpoints during the Crossing (at caches or landmarks). Merge verbs (for example, slide and crouch on the same input, and the thruster on a swipe). Publish a fixed default layout and allow fine-tuning of it.

## 8. Moderate: core loop and progression gaps

- **No failure model.** What happens when the droid dies mid-Expedition: the whole run is lost, the Leg restarts, or there is a checkpoint? With 60–90 minute runs this choice matters a great deal, and it is not stated.
- **Repetition:** every Leg is Crossing → waves → boss. By Leg 3 the structure is predictable. Only the objectives vary.
- **Loot comparison without UI:** banning rarity colours and stat cards is reasonable, but the player still needs some way to compare a barrel against a magazine. The Workbench being "a 3D scene, not a menu" doesn't explain how that works.
- "Limited carry slots" are mentioned but not defined.
- **Navigation:** there is no minimap, and only the Site has a landmark. Players who go off-route to scavenge have no way back to explored caches. Semi-open terrain needs secondary landmarks.

## 9. Moderate: process and validation

- **Success criteria are subjective** ("doesn't think browser game", "looks heavy"). Add measurable proxies: playtest ratings, fps on a named device, and the share of Alert failures players attribute to themselves in a survey.
- **No kill or pivot gates.** Milestone 1 should end with an explicit go/no-go on feel and mobile performance before the Crossing is built.
- **Milestone 5 ("content and polish") is most of the project** in one line. Break it up.
- **Missing sections:** narrative or motivation (*why* cross the frontier?), difficulty settings, audio and visual accessibility beyond damage numbers, and enemy-count and performance budgets per scene.

---

## Summary

| # | Flaw | Severity |
|---|---|---|
| 1 | Feature scope (especially humanoid animation) far exceeds a solo, code-only pipeline | Critical |
| 2 | Browser/WebGL stack and synthesized audio work against the quality and mobile targets | Critical |
| 3 | Stealth pillar with only loud weapons and no silent tools | Major |
| 4 | Alert consequence can snowball into a death spiral; rules undefined | Major |
| 5 | Long, camera-tightening reloads become friction and a hazard over time | Major |
| 6 | White-on-sand enemies and tiny diegetic readouts hurt readability | Major |
| 7 | Too many verbs and long sessions for mobile parity | Major |
| 8 | No death model, repetitive Leg structure, loot comparison unclear | Moderate |
| 9 | Subjective success criteria, no go/no-go gates, missing sections | Moderate |

**The main issue:** r2 corrected r1's "mini-game" feel by adding features associated with prestige (third-person humanoids, authored reloads, stealth, bosses, full mobile parity). The quality bar in §0 is better served by *fewer* features executed well. The vertical slice in milestone 1 is the right test. It should be used to decide what to cut, not just to prove the first item on a long list.
