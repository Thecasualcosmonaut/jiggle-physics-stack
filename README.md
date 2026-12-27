# Jiggle / Soft-Tissue Physics Stack — Handoff Packet

**Date:** 2026-12-27  
**Budget:** $0 (MIT / BSD-3-Clause only; no paid asset store packages)  
**Target:** gacha-style 3D characters — breasts, glutes, belly, thighs, plus cloth/hair secondary motion.

Everything here is a source snapshot at a pinned commit. (The .zip is trimmed for chat delivery; the full vendor/ trees are at /home/hermes/handoff/jiggle-stack/vendor/.) No accounts, no licenses to buy, no binary-only drops.

## The stack in one screen

| Requirement | Unity (gacha/mobile default) | Unreal Engine |
|---|---|---|
| Spring/jiggle for chest, glutes, hair, skirt chains | **UnityJigglePhysics** (MIT) or VRM SpringBone 1.0 (free spec) | **KawaiiPhysics** (MIT) |
| Mesh-level contact, dents, volume-preserving flesh | **MallangPhysics** — Unity 6.3 URP beta (MIT) | **MallangPhysics** (MIT) |
| Cloth, muscle/secondary deformation | **SPCR Joint Dynamics** (MIT) | UE Chaos Cloth (built in) |
| Muscle flex / cinematic-quality fat | pose-space correctives or ML deformer (in-house) | **Chaos Flesh** + **ML Deformer** (both in UE 5.6+) |
| Reference math to port / write your own solver | **xloveee/jiggle-physics** (BSD-3) | same |

If you only remember one thing: **bones make jiggle, vertices make flesh.** Bone springs are cheap and ship on mobile; vertex-level soft body is what gives dents, volume, and contact. Start with bones, add the mesh layer only where the camera will notice.

## Folder map

```
README.md                    ← you are here
01_STACK.md                  ← why these tools, feature matrix, rejected paid tools
02_ARCHITECTURE.md           ← layer model, frame order, tuning numbers, perf budget
03_INTEGRATION_UNITY.md      ← step-by-step for the Unity track
04_INTEGRATION_UNREAL.md     ← step-by-step for the Unreal track
05_HANDOFF_CHECKLIST.md      ← acceptance criteria + open questions for the next dev
07_THREEJS_BLENDER.md        ← free-only three.js runtime + Blender authoring track
08_MOTION_POSING.md          ← SOTA motion generation / mocap / posing research + tools
09_VRM_AND_ENGINES.md        ← what VRM is + engine choice for waifu/gacha characters
06_LICENSES.md               ← license table
MANIFEST.txt                 ← pinned commits of vendor snapshots
vendor/                      ← source snapshots
  KawaiiPhysics/             (MIT) pafuhana1213/KawaiiPhysics @ 7583612, 2026-12-26
  MallangPhysics/            (MIT) wjsekrud/MallangPhysics @ 2e1fd7f, 2026-11-14
  SPCRJointDynamics/         (MIT) SPARK-inc/SPCRJointDynamics @ 7ebe63e, 2023-10-19
  UnityJigglePhysics/        (MIT) naelstrof/UnityJigglePhysics @ 859d303, 2026-12-05
  jiggle-physics/            (BSD-3) xloveee/jiggle-physics @ cfd5e60, 2026-09-07
```

## 30-minute quick start

1. Pick a track in `01_STACK.md`.
2. Open the engine integration doc for that track and follow the "minimum viable jiggle" section.
3. Tune from the numbers table in `02_ARCHITECTURE.md` (they are measured/community-typical values, not guesses).
4. Run the acceptance checklist in `05_HANDOFF_CHECKLIST.md` before calling it done.
