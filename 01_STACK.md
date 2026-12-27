# 01 — Stack Decision

## Scope

Free-only soft-tissue / "jiggle" physics for stylized anime characters: breasts, glutes, belly, thighs; secondary cloth and hair; 60 fps on the target platform (assume mobile for the Unity track, PS5/PC for Unreal).

**Hard constraint:** $0 assets. Everything in `vendor/` is MIT or BSD-3-Clause.

## Recommended stack

### Unity track (default for gacha — Unity is what the genre ships on)

| Layer | Choice | Why |
|---|---|---|
| Core jiggle | **UnityJigglePhysics** (MIT, jobs-based, squash & stretch, scene + personal colliders) | Actively maintained (Dec 2026), cheap, no dependencies |
| Standard-format fallback | **VRM SpringBone 1.0** / UniVRM (free spec) | Interop with VRM tooling and external pipelines |
| Contact / volume / dents | **MallangPhysics** Unity 6.3 URP beta (MIT) — opt-in | The only free mesh-level soft-flesh option in 2026; it is beta, so gate it behind a quality setting |
| Cloth / muscle-ish secondary | **SPCR Joint Dynamics** (MIT) | Free OSS cloth/muscle deformation used in JP character pipelines |
| Reference/own solver | **xloveee/jiggle-physics** (BSD-3) | Engine-agnostic, closed-form stable damped spring, colliders, weight map concept; port it if you want zero plugins |

Tuning note: MagicaCloth2 is the usual "AAA" Unity answer but it is paid (~$25+). UnityJigglePhysics + painted vertex offsets covers gameplay cameras; if a later milestone can spend money, MagicaCloth2 is the upgrade, not a dependency.

### Unreal track

| Layer | Choice | Why |
|---|---|---|
| Chains | **KawaiiPhysics** (MIT) | Free, 3.5k+ stars, the community default, AnimGraph node, sphere/capsule/plane collision, fixed bone lengths |
| Mesh flesh | **MallangPhysics** UE 5.6–5.8 (MIT) | GPU contact while touching, off-screen pause, crowd LOD |
| Muscle flex + film-grade fat | **Chaos Flesh** (engine, 5.6+) + **ML Deformer** (engine) | Tetrahedral muscle+fat sim, quasi-static bake → ML deformer for real-time (~0.3 ms in the Witcher 4 demo pipeline) |

## Feature matrix

```
                     bone jiggle   contact dent   volume preserve   muscle flex   mobile
UnityJigglePhysics        ✓             ✗              ~               ✗            ✓
VRM SpringBone 1.0        ✓             ✗              ✗               ✗            ✓
SPCR Joint Dynamics       ~             ✗              ~               ~            ✓
MallangPhysics            ~             ✓              ✓               ✗            beta
KawaiiPhysics             ✓             ✗              ✗               ✗            ~
Chaos Flesh               ~             ✓              ✓               ✓            ✗
```

## Not in this stack (paid — do not add without a budget ask)

- **MagicaCloth2** (Unity, ~$25–100) — best Unity cloth/BoneSpring if money appears.
- **Flesh Dynamics** (Unity + UE, $15–30) — paid rival to MallangPhysics.
- **NordVader FleshAutoRig** (UE 5.8) — auto rigging; commercial.
- **Dynamic Bone** (Unity, $20) — legacy; superseded.
- **Ziva VFX / Ziva RealTime** (DNEG), **Houdini Vellum**, **Marvelous Designer** — offline/film pipeline.
- **VRChat PhysBone** — free but only relevant if targeting VRChat.

## Risks / honest caveats

1. **MallangPhysics is young** (repo created 2026-10, ~29 stars). It is the best free contact solver in 2026 but budget a day for integration bugs; keep the bone-spring path as fallback.
2. **Unity track has no free magica-quality cloth.** SPCR is 2023-era and less polished for layered clothing; acceptable for skirts/capes at gacha camera distance.
3. **Muscle** (contraction/flex) is not solved by any free runtime spring. Use pose-space correctives/blend shapes or an ML deformer trained from Chaos Flesh (UE) — or accept jiggle-only for now.
4. **Licenses**: ship the LICENSE files from `vendor/`. Attribution required for BSD-3 (xloveee/jiggle-physics) and MIT (copyright notices).
5. **Mobile**: limit bone chains (1–4 per soft part), disable off-screen, cap substeps at 2 on low-end devices.
