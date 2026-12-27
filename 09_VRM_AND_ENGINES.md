# 09 — VRM primer + engine choice for a waifu/gacha character

## What is VRM?

A **VRM** is an open avatar file format (`.vrm`) — a glTF 2.0 file with a contract on top, maintained by the VRM Consortium (pixiv/VRoid). It is the de-facto standard for anime / VTuber / VRChat-style characters.

Plain glTF is a generic 3D scene. VRM is a *humanoid avatar* with rules every consumer can rely on:

- **Standard humanoid skeleton** — fixed bone names and hierarchy (hips, spine, arms, legs, fingers), so any VRM-aware app can retarget animation onto the character with zero per-model setup.
- **Blend-shape presets** — named expressions (blink, happy, angry, sad, AA / IH / OU / EI vowels, look-at targets) instead of arbitrary morph names.
- **MToon** — the built-in cel/outline shader that produces the anime look.
- **Spring bones** — `VRMC_springBone` (VRM 1.0) / `VRMSpringBone` (0.x): physics for hair, skirts, chest, tails stored in the file, with colliders and angle limits. `three-vrm` and UniVRM simulate them at runtime (see `07_THREEJS_BLENDER.md`).
- **Metadata and license flags** — per-asset permission flags (redistribution, modification, commercial use), first-person mesh, look-at limits, thumbnail.

Versions:
- **VRM 0.x** — older; VRChat and older VTuber software.
- **VRM 1.0** — current: `VRMC_*` extensions, cleaner humanoid section, spring-bone limits. What three-vrm targets.

Ecosystem:
- **VRoid Studio** (free) — author and export VRM.
- **UniVRM** (Unity) — import/export and runtime.
- **three-vrm** (web) — load, render, spring bones.
- **VRM Add-on for Blender** — import/export.
- **VSeeFace / Warudo / VNyan / VRM Posing Desktop** — VTubing and viewing.
- **VRChat** — via VRM → FBX conversion.

In this pipeline: **VRoid/Blender → `.vrm`** is the "portable waifu" — bones, expressions, toon shading and jiggle spring data travel inside the file. Blender can also export plain glTF with baked jiggle when a loader does not support VRM.

## Engine choice for waifu building

The model is made in VRoid Studio / Blender, not in the engine. The engine only plays it. Pick the runtime by where the character has to live.

### Unity — the default pick

- The waifu/VRM center of gravity: UniVRM, MToon + lilToon cel shaders, VRM SpringBone, UnityJigglePhysics, SPCRJointDynamics. Every anime-avatar tool and VRChat-friendly workflow lands here first.
- Free for personal use; the jiggle stack already has a full Unity track (`03_INTEGRATION_UNITY.md`).
- URP is fast and mobile-friendly for gacha targets.
- Downsides: license/trust baggage, closed source.

### Unreal Engine 5 — maximum fidelity

- Best renderer: Lumen, subsurface scattering, Chaos Flesh (real muscle/fat sim), ML Deformer (~0.3 ms), IK Retargeter. Cinematic close-ups of skin and fat deformation look best here.
- Anime cel shading is doable, but it is not the native style of the ecosystem, and it is heavier for gacha/mobile scale.
- Pick this for a high-fidelity showcase or if pushing soft-body physics is the point — not for a VRM avatar running within a week.

### Godot 4 — free/MIT and light

- MIT license, tiny, good 2D/3D, Jolt physics, community VRM add-ons and spring-bone ports.
- Fine for a solo indie waifu game; smaller anime-shader/rigging ecosystem than Unity; status of the jiggle integration is unverified.

### three.js — the web target

- `three-vrm` spring bones plus a port of `jiggle-physics.js`; shareable in a browser, no engine install.
- Best for a dress-up / viewer / toy; worst for a full game loop.

### Verdict

**Blender or VRoid → VRM → Unity** for a playable or VRM-based waifu. Swap the runtime to Unreal only when fidelity is the whole point; Godot if an MIT-licensed indie runtime matters; three.js if it must live in a browser.
