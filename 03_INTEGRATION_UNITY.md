# 03 — Unity Track Integration (free stack)

Target: Unity 6 (6000.x) or 2022 LTS, URP; mobile gacha character.

## 1. Minimum viable jiggle (30 min)

1. Add **UnityJigglePhysics** via Package Manager → Add package from git URL:
   `https://github.com/naelstrof/JigglePhysics.git#upm` (or pin a release tag, e.g. `v15.0.0`; the vendor snapshot here is commit `859d303`).
   – Also available on OpenUPM as `com.gator-dragon-games.jigglephysics`.
2. Drop the `JigglePhysicsUpdater` prefab (shipped in the package) into the scene, or call its update events from your own loop (see `JiggleUpdateExample.cs` in the package).
3. On the character prefab, add a Jiggle Rig to the breast / glute / hair / skirt root transforms.
   - Create settings via right-click in Project → Create → Jiggle settings prefab; override per-part values.
   - **Motionless Root** = on for parts that branch from a static root (typical for chest, hair, skirt).
   - **Excluded Transforms** = anything under the root that should not simulate.
   - **Stiffness** is the primary knob; drag/air drag and stiffness drive the wobble. Keep values in 0–1 (it's a Verlet solve, authorable not physical).
4. Add **personal colliders** (per-rig) for torso/arm shapes, and **scene colliders** via `JiggleColliderExample` (they collide with all rigs).
5. Test in the editor with the acceptance checklist (`05_HANDOFF_CHECKLIST.md`).

## 2. Better quality: weight-painted vertex offsets (still free)

Bone springs move the whole part rigidly. For "fat" behaviour, layer vertex offsets on top:

- Author a weight map (per-vertex 0–1, or a texture RGBA = up to 3 zones) on the mesh — chest, glute, belly.
- Per frame: `vertex.position += w * offset(zoneBone)` after skinning, in the shader or a compute path.
- Use the **xloveee/jiggle-physics** math as the reference: one damped oscillator per zone in the parent's accelerating frame, closed-form step, `x'' = -ω² x - 2ζω x' - a_parent + g`; spheres/capsules/planes projected after the step.
- Values: see the tuning sheet in `02_ARCHITECTURE.md` (breast 3.2/4.4/4.4 Hz, glutes 4.2/5.0/5.2 Hz).
- Keep it to 3 zones max on mobile; 1 zone on low-end.

If you need a Unity-side reference for a jobs-based squash/stretch rig, `vendor/UnityJigglePhysics` is the whole package — read its solver instead of re-deriving.

## 3. Mesh-level contact (optional, beta)

**MallangPhysics** (MIT) — Unity 6.3 + URP beta:
- Package Manager → Add package from git URL:
  `https://github.com/wjsekrud/MallangPhysics.git?path=/Unity/com.wjsekrud.mallangphysics`
  (vendor snapshot `vendor/MallangPhysics`, 2026-11-14; the repo also ships the UE plugin).
- Bake once in the editor → add one component; deformation runs on the GPU; contact is only computed while something touches the mesh or a dent is recovering; small/off-screen meshes pause.
- Gate behind a quality setting; keep bone springs as the fallback path.

## 4. Cloth / skirt / secondary

**SPCR Joint Dynamics** (MIT) — bone-based skirt/hair solver (mass-spring-damper, constraint-based):
- Package Manager → git URL: `https://github.com/SPARK-inc/SPCRJointDynamics.git?path=unity/Packages/SPCRJointDynamics` (snapshot `7ebe63e`).
- Requires: .NET 4 / API compatibility, Allow 'unsafe' Code enabled.
- Add `SPCRJointDynamicsPoint` to every child bone that should move; add `SPCRJointDynamicsController` to the character root; set Parent Transform; click **Automatically detect the root points**; pick a constraint preset; pre-calculate constraints.
- Good for skirts and long hair; not a breast/glute solver.

## 5. Order of work

1. UnityJigglePhysics on chest + glutes + hair (day 1).
2. Tune with the numbers table on walk / run / stop / jump / turn (day 1–2).
3. Colliders, self-clip fixes, LOD ladder (day 2–3).
4. SPCR for skirt/cloth (day 3–4).
5. Weight-painted vertex offsets for belly/thigh softness (optional, +1 day).
6. MallangPhysics contact for hero character / close-up mode (optional, +1–2 days, beta risk).

## Known gaps on the free Unity track

- No free equivalent of MagicaCloth2's MeshCloth quality for layered clothing. If cloth is a hero feature, either budget for MagicaCloth2 later or expect more manual weight work.
- Muscle flex is not handled; use blend-shape correctives driven by joint angle if needed.
