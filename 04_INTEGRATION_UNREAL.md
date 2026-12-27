# 04 — Unreal Track Integration (free stack)

Target: UE 5.6–5.8, Windows x64. Everything here is $0.

## 1. KawaiiPhysics (bone chains: hair, skirt, tails, chest) — 20 min

1. Copy `vendor/KawaiiPhysics/Plugins/KawaiiPhysics` into your project's `Plugins/` folder (or add as a project plugin) and build. Repo: `pafuhana1213/KawaiiPhysics` (MIT, snapshot `7583612`, 2026-12-26; 3.5k+ stars).
2. Open the character's AnimBP → add a **KawaiiPhysics** node in the AnimGraph after the main pose node.
3. Add `KawaiiPhysics` component to the character (or use the node's properties) and set up:
   - Root bone(s) of the chains (hair, skirt, breast bone if used).
   - Colliders: sphere / capsule / plane, positioned in the viewport, colors editable in Editor Preferences.
   - Parameters: stiffness, damping, gravity, angle limits; bone lengths are kept fixed so chains don't collapse.
4. It's a PhysX-free algorithm — cheap at runtime. Use it for chains and cloth-like bone setups; not for mesh-level skin deformation.

## 2. MallangPhysics (mesh-level contact, dents, jiggle) — 30 min

Source: `vendor/MallangPhysics` (MIT, snapshot `2e1fd7f`, 2026-11-14); repo `wjsekrud/MallangPhysics`.

Two install options:
- **Prebuilt:** download `MallangPhysics-1.0.0-UE5.x-Win64.zip` from the repo's Releases, unzip `SoftbodySystem` into `<Project>/Plugins/`. Works in Blueprint-only projects; builds in Development and Shipping (not DebugGame).
- **Source:** copy `Unreal/SoftbodySystem` into `<Project>/Plugins/` and build (same source compiles on 5.6, 5.7, 5.8).

Then: follow Quick Start at `wjsekrud.github.io/MallangPhysics/Quick-Start` — bake the mesh once in the editor (creates the Softbody/Lit material), add one component to the character. Contact is computed on GPU only while touching / recovering; off-screen and tiny meshes pause; crowds can keep jiggle only.

Caveats: young project (~29 stars, Oct 2026); author notes limited issue response after Nov 2026 — community answers in Discussions. Budget a day for integration.

## 3. Chaos Flesh + ML Deformer (muscle flex and film-grade fat) — engine features, free

Pipeline (from Epic's Chaos Flesh 5.6 tutorial, simplified):

1. Enable plugins: **Chaos Flesh**, **ML Deformer Framework**, **ML Deformer Neural Morph Model**.
2. Import skeletal mesh + muscle meshes + fat layer + skin. Create tetrahedral meshes from musculature and fat (Dataflow).
3. Constraints: kinematic constraints from skeleton (LBS skin weights drive muscles); weak spring constraints between muscle pieces (fascia-like); spring bindings for muscle–fat coupling (sliding + fixed-length constraints in 5.6).
4. Muscle fibers: paint origin/insertion vertices, compute fiber field, compute muscle activation data; paint/set activation parameters and length-activation curves.
5. Run quasi-static sim with animations; cache 90+ frames; couple fat tetra mesh and skin.
6. Train **ML Deformer** on the cached geometry (pose-driven and/or curve-driven); for generalization use thousands of frames of pose coverage (Witcher 4 demo: 5,000 frames, 30 activation curves, ~0.3 ms inference).
7. Runtime: ML Deformer runs on the skeletal mesh; keep Chaos Flesh caches for close-ups/cinematics.

Notes:
- Chaos Flesh is still labelled **Experimental** in 5.6 docs; UE 5.9 docs exist — treat as production-capable for hero assets, not for every NPC.
- This is the only free route to real **muscle flex**; springs and KawaiiPhysics only give wobble.
- For a gacha-sized roster, use it on the hero/5-star characters only; bake and ship the deformer, not the sim.

## 4. Suggested assembly

- **All characters:** KawaiiPhysics for hair/skirt/chest chains (cheap, proven).
- **Hero/close-up characters:** add MallangPhysics for contact/volume; optionally Chaos Flesh + ML Deformer for muscle.
- **Crowds/NPCs:** KawaiiPhysics 2-bone chains only, or physics off.
- Tuning values and collision guidance: `02_ARCHITECTURE.md`.

## Known gaps

- Chaos Flesh + ML Deformer is a content pipeline (tet meshes, fiber painting, training) — budget artist time, not just eng time.
- MallangPhysics' Unity version is beta; UE is the primary target of the project.
