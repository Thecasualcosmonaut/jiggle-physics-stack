# 02 — Architecture, Tuning, Performance

## Layer model (top to bottom)

1. **Skeleton / animation** — LBS as usual. Everything else is additive.
2. **Muscle** (optional, expensive) — contraction driven by joint rotation (pose-space correctives) or Chaos Flesh + ML Deformer. A spring cannot fake this.
3. **Fat / soft tissue** — the jiggle layer. Two implementations, pick per part:
   - *Bone spring*: a few bones per part, each a damped oscillator chasing the animated pose. Cheap, mobile-safe, no volume change.
   - *Mesh soft body*: weight-painted vertices displaced by one or more soft "zones". Gives dents, bulge, volume preservation, contact. Use where the camera gets close.
4. **Skin detail** — normals, wrinkle maps, subsurface; not physics.
5. **Cloth** — separate solver (SPCR / Chaos Cloth / MagicaCloth2 if bought).
6. **Hair / accessories** — ordinary spring chains, same solver as fat but different parameters.

## Per-frame update order

1. Sample input motion: parent bone acceleration (not world velocity — use acceleration in the shape's local frame).
2. Step the solver at a **fixed 120 Hz** (or accumulate and expose `alpha` for interpolation), independent of render fps.
3. Apply collisions after the step: push the soft point out of sphere/capsule/plane colliders along the normal, remove inward velocity (restitution 0), optionally re-project length constraint.
4. Write back: rotate/scale bones toward simulated positions (swing-only rotation avoids twist explosions), or displace vertices via the weight map.
5. Blend with animation by a 0–1 `blend` factor (lets designers turn physics down per character/camera).

**Stability rules:** clamp `dt`; use the closed-form damped-oscillator step (xloveee does this) or 2–6 substeps with Verlet; never let a spring's travel be unbounded — clamp to a max offset (tanh easing is nicer than a hard stop).

## Tuning sheet (starting values)

Per-axis springs — x across body, y up/down, z out of body:

| Part | Frequency (Hz) | Damping ratio | Max travel |
|---|---|---|---|
| Breast | 3.2 / 4.4 / 4.4 | 0.25 / 0.30 / 0.35 | 3.0 / 4.0 / 2.5 cm |
| Glute | 4.2 / 5.0 / 5.2 | 0.30 / 0.35 / 0.40 | 1.4 / 2.0 / 1.2 cm |
| Belly (if simulated) | 2.0–3.0 | 0.3–0.4 | 1–2 cm |
| Hair chain | 1.5–3.0 | 0.2–0.4 | length-based |
| Cloth hem/skirt | 1.0–2.5 | 0.2–0.5 | length-based |

Heuristics from the docs/sources:
- **Frequency = bounce speed.** Lower = softer, slower, swings further. Fat/gland: 2–4 Hz. Firm glute: 4–5 Hz. Muscle: 6+ Hz.
- **Damping ratio** 0 = rings forever, 1 = settles with no overshoot. Flesh sits around 0.25–0.4; higher reads dead.
- **Never hard-stop at travel** — ease into the limit (`tanh`), or you get a visible "clunk".
- **Gravity is a lean/fall effect.** Upright in bind pose the part should not sag; scale gravity so it only hangs when the body tilts or lies down. (Some systems call this "gravity falloff".)
- **Axis freedom**: side-to-side usually moves less than up/down and out. Don't use one isotropic spring.
- **Stagger phases/frequencies** between zones so left and right wobble out of sync — synchronised bounce reads as a single blob.
- **Volume preservation**: when the part extends it thins; when compressed it spreads. Bone scale should follow the same rule.
- **Muscle vs fat in the same layer**: don't try to do both with one spring. Flex = corrective/deformer; wobble = spring.

## Collision

- Use capsule colliders along torso, arms (upper arm + forearm), thighs, and hands; a sphere for each breast is not enough at high jiggle.
- Keep colliders hidden, on a dedicated layer, and excluded from rendering/physics picking.
- Mesh-level systems (MallangPhysics/Flesh Dynamics style) still need "personal" colliders to stop a limb passing through the chest; self-collision is the expensive part.
- Test motion: walk, sprint, hard stop, jump land, turn-in-place, arm-cross, close-up touch. The four failure modes are clipping, perpetual ringing, velocity blow-up after teleport, and seam tearing.

## Performance budget (measured/reported)

- **Bone springs:** ~20–40 µs per character per frame for an 8-point full-body rig (khymera-engine docs); 4-part tissue springs are microseconds.
- **Mesh soft-body zone (dome):** ~0.8 ms/frame for a 320-particle lattice at 120 Hz with 3 iterations (JellyBody reference). Budget ~0.2–0.5 ms per character for 2–4 zones on desktop; more on mobile.
- **Chaos Flesh + ML Deformer:** ML deformer inference ~0.3 ms/character (Witcher 4 Kelpie, from Epic's write-up). The offline sim is the expensive part.
- **Mobile rules:** 1–4 bones per soft part; 1–2 soft zones max; pause off-screen; reduce to jiggle-only in crowds; avoid mesh self-collision; 2 substeps max.
- **LOD ladder:** far = no physics; mid = 2-bone spring; near/close-up = mesh soft body + contact.

## Reusable source of truth

`vendor/jiggle-physics/jiggle-physics.js` is the cleanest free reference for the math:
`x'' = -ω²x - 2ζωx' - a_parent + g` solved in closed form, `vertex += Σ weight_b * offset_b`, plus sphere/capsule/plane collision projection.
Port this first if you build in-house; it has no engine dependencies and a WebGL demo.
