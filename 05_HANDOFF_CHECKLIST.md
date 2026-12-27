# 05 — Handoff Checklist (acceptance criteria)

## Done means

### Motion tests (character on flat ground, default camera distance)
- [ ] Walk cycle: chest/glutes/hair sway, no clipping through torso or clothes.
- [ ] Sprint → hard stop: flesh overshoots once, returns within ~1 s, no ringing.
- [ ] Jump → land: compresses/bulges, recovers; no explosion on landing.
- [ ] Turn in place 90°/180°: no perpetual spin; settles.
- [ ] Teleport / respawn: no velocity spike (reset solver on teleport).
- [ ] Arm-cross / crouch / sit: no hand or knee through chest or glutes.
- [ ] Extreme framerate (30 fps cap / time dilation): identical behaviour (fixed 120 Hz step).
- [ ] Camera close-up with contact (if mesh layer enabled): dent appears, bulges around it, skin drags, recovers.

### Performance tests (target device, not editor)
- [ ] Jiggle-on cost fits the frame budget at 60 fps (log a profiling marker; record ms/character).
- [ ] Off-screen and far-LOD characters cost ~0 (no solver tick, or LOD0 physics off).
- [ ] Crowd scene: jiggle-only LOD path active; counts documented.
- [ ] Memory: no per-frame allocations in the solver.

### Content / pipeline
- [ ] A second character prefab can be set up from settings presets without code changes.
- [ ] Weight maps / collider layouts documented for the art team.
- [ ] Every third-party LICENSE file ships in the build's notices.
- [ ] Vendor snapshots used in the build have commit hashes recorded (`MANIFEST.txt`).

## Open questions for the next dev

1. **Engine and target platform** — Unity (mobile gacha) or Unreal? The docs cover both; confirm before integrating.
2. **Character count on screen** — 1–3 (turn-based) vs dozens (crowd) changes the LOD strategy.
3. **Close-up camera?** If yes, mesh-level contact (MallangPhysics) is worth the beta risk; if no, bone springs are enough.
4. **Muscle flex required?** Only Chaos Flesh + ML Deformer gives this for free (UE); on Unity it means pose-space correctives or accepting jiggle-only.
5. **Cloth quality bar** — if skirts/capes need layered drape, either budget for MagicaCloth2 (paid) or commit artist time to SPCR weights.
6. **Engine version pin** — MallangPhysics requires UE 5.6–5.8 or Unity 6.3 URP beta; KawaiiPhysics builds on UE4.20+ / UE5.x; UnityJigglePhysics works on 2021+.

## Where to start tomorrow

1. Open `01_STACK.md`, confirm the engine track.
2. Follow the matching integration doc, minimum viable jiggle section.
3. Copy the tuning table, run the motion tests, write down the numbers you ship.
4. Log performance numbers in this file under a new "Results" heading.
