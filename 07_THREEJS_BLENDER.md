# 07 — three.js and Blender (free-only)

Two additions to the stack: the browser runtime and the authoring/animation side. All free; licenses noted.

## three.js (runtime)

There is no spring-bone physics in core three.js. Free options, in order of usefulness for an anime/gacha character:

1. **`@pixiv/three-vrm` — the `three-vrm-springbone` package (MIT)** — the main pick.
   - Implements the VRM 1.0 `VRMC_springBone` spec: `VRMSpringBoneManager`, `VRMSpringBoneJoint`, sphere/capsule colliders with an `inside` option, and `VRMC_springBone_limit` (angle limits) since v3.6.0.
   - Works **standalone**: you can create a `VRMSpringBoneJoint(bone, child, settings)` on any `Object3D` chain without loading a VRM — see the package's `examples/single.html`, `collider.html`, `inside-collider.html`.
   - Update once per frame (after animation): `springBoneManager.update(delta)`; call `setInitState()`/`reset()` after teleporting.
   - Same Verlet model as the Unity/Blender side, so stiffness/drag values transfer roughly.
2. **xloveee/jiggle-physics (BSD-3)** — already in `vendor/jiggle-physics/`. Dependency-free JS; the closest thing to a portable spec: weight map + one damped spring per zone, closed-form step, sphere/capsule/plane collision. Port `jiggle-physics.js` straight onto a `SkinnedMesh`'s `geometry.attributes.position` for weight-painted vertex jiggle (bone springs can't do volume/contact).
3. **GPU path (optional):** three.js `WebGPURenderer` + TSL compute shaders (`examples/webgpu_compute_cloth.html`: Verlet cloth in compute) and `NeDO-Web-Sim` (WebGPU tetrahedral soft bodies with three.js bindings, `createThreeBinding` writes positions/normals into standard geometry attributes). Overkill for one character; useful for crowds or real contact.
4. **Collision helpers:** three-vrm's `VRMSpringBoneCollider` + helpers is the free, ready-made path; no need for a physics engine (Rapier/cannon) for jiggle.

**Blender → three.js pipeline**
- Option A (runtime physics): author the model in Blender, export a **VRM** with spring-bone settings (VRM Add-on for Blender), load with three-vrm — physics runs in the browser.
- Option B (baked): tune and **bake to keyframes** in Blender, export glTF; works in any loader with zero runtime cost. glTF itself has no spring-bone extension (VRM's `VRMC_springBone` is the de-facto one).

## Blender (authoring)

Blender ships no built-in jiggle-bone checkbox. Free add-ons, all GPL-3, current as of Dec 2026:

| Add-on | Version / date | Best for | Notes |
|---|---|---|---|
| **Jiggle Physics** (naelstrof) | 4.6.4, 2026-12-25, Blender 4.2+ | general jiggle, same solver as UnityJigglePhysics | Fork of Wiggle 2; 0–1 params, squash & stretch, scaled-empty colliders, limited mesh collision, live viewport, **must bake before render**; extensions.blender.org/add-ons/jiggle-physics |
| **Wiggle Bones** (Hans_xwh) | 1.2.0, 2026-05-30, Blender 4.5+ | chains needing pinning + mesh collision | Refactor of Wiggle 2 for Blender 5.0; pin solvers (Forward/Backward/Mixed/Dual), collision with meshes/collections incl. friction/bounce/stickiness, one-click bake with preroll; 42k+ downloads |
| **EXea Jiggle** (Axnise) | 1.1.0, 2026-09-06, Blender 4.2+ | layered per-bone tuning | Jiggle layers with solo/mute, chain dynamics, Soft/Medium/Firm presets, bake into Action |
| **JiggleKit Free** (mendbox) | 1.2.0, Blender 4.2+ | fast setup on body regions | One-click **Create Jiggle from Selection** with Chest/Belly/Hips/Ears/Hair/Tail/Cloth presets, adds bones + weights + colliders; free limits: 8 simulated bones/file, 250-frame bake (full version $12) |

**No add-on required (built-in, tested on 4.2/5.2 per Mendbox guide):**
- **Cloth strip + Damped Track**: a thin cloth strip along the chain, pinned at top, bones track its rows → bake → delete strip. Best native method for hair/tails.
- **Soft-body edge + Goal**: one edge object with a `goal` vertex group, Damped Track onto the tip; good for chest/belly/ears. High Goal Damping (~6) settles swings, long edge (~1 m) stabilises.
- **Offset keys**: hand-keyed lag for a quick one-shot.

**Shape keys**: for the "volume preserve" look, pair any bone system with corrective blend shapes driven by bone rotation/scale (pose-space correctives) — free, and the only way to fake muscle without a sim.

## Recommended free pipeline for a three.js + Blender project

1. **Blender:** rig → jiggle with **Jiggle Physics** (matches the Unity solver) or **JiggleKit Free** for chest/hips presets → live-tune → colliders.
2. **Export:** VRM for runtime springs (three-vrm), and/or bake to keyframes and export glTF.
3. **three.js:** `three-vrm-springbone` for the spring chains + port `jiggle-physics.js` weights if you want vertex-level softness; colliders from three-vrm.
4. **Blender and three.js share the same Verlet/damped-spring math** — tune once in Blender, carry the numbers across (see `02_ARCHITECTURE.md`).

## Free-only caveats

- Blender **does not export physics to glTF** — bake or use VRM.
- Add-ons only simulate bones; no mesh-level soft tissue (except cloth/soft-body hacks above).
- three-vrm springbones are CPU; fine for 1–2 characters, not a crowd (use baked or GPU).
