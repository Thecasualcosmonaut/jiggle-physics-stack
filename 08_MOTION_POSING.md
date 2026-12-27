# 08 — Motion & Posing: SOTA research and tools (as of Dec 2026)

Free/open first, with the paid tools that matter flagged. One-line verdicts; links are in the repo/notes.

## 1. Text → 3D motion generation

- **HY-Motion 1.0** — Tencent Hunyuan, open weights (Dec 30 2025), arXiv 2512.23464.
  - First text-to-motion model scaled to **billion parameters**: DiT + flow matching, predicts SMPL-H (201-dim) skeletons.
  - Trained on 3,000+ h pretrain + ~400 h high-quality fine-tune (GVHMR-processed in-the-wild video + mocap + 3D assets); DPO + Flow-GRPO alignment.
  - Pure text + desired duration; no keyframe/constraint control. Successor to MDM/MotionDiffuse-style models; strong instruction following.
  - HF Space exists; license = Tencent Hunyuan Community License (check redistribution).
  - Verdict: best open text→motion for emotes, idles, dances, scripted NPC bits.
- **Kimodo** — NVIDIA SIL, arXiv 2603.15546, models through v1.2 (Oct 15 2026).
  - Kinematic motion diffusion trained on **700 h optical mocap** (Bones Rigplay) + open BONES-SEED 288 h.
  - Control-rich: text + full-body pose keyframes + end-effector positions/rotations + 2D paths/waypoints — "director-style" editing.
  - Two-stage root/body denoising to kill floating and foot skating; postprocess for foot-slide/constraint repair.
  - Skeletons: SOMA (SOMA-X), SMPL-X, Unitree G1. NVIDIA Open Model License; RP-v1.2 "ready for commercial use", some SEED variants research-only.
  - Verdict: best open text+constraint model; the one to use when you want a specific pose/landmark hit.
- **GENMO / GEM** — NVIDIA, ICCV 2025 Highlight, arXiv 2505.01425.
  - Dual-mode: a *single* model both **estimates** motion (video / 2D / camera → SMPL) and **generates** it (text / music / keyframes). Windowed diffusion transformer, contact labels.
  - Verdict: the unification paper; use it if you want video→motion and generation in one checkpoint.
- **Rokoko Create text-to-motion** — free tier: unlimited text-to-motion clips, 5 Studio imports/mo, commercial use allowed per FAQ. Cloud, no GPU needed.
- Classic paper baselines worth knowing: MotionDiffuse, MDM, T2M-GPT, MotionGPT (HumanML3D 263-dim era).

## 2. Video → motion (markerless mocap)

- **SAM 3D Body (3DB)** — Meta Superintelligence Labs, Nov 19 2025, CVPR 2026, arXiv 2602.15989.
  - Promptable single-image full-body mesh recovery: body, hands, feet, in one model; 2D keypoint / mask prompts; 7 M annotated images; SOTA on 3DPW/EMDB/RICH/COCO/LSPET (PA-MPJPE 33.2 3DPW).
  - New **MHR (Momentum Human Rig)** parametric body, decoupled skeleton/shape, open source alongside 3DB; ViT-H 631M and DINOv3 840M variants.
  - Verdict: best single-frame pose recovery → pose reference for a key pose.
- **GVHMR** — open-source video→SMPL(-X) for in-the-wild footage; strong enough that HY-Motion used it to build training data.
- **WHAM / TRAM** — classic video HMR baselines; GENMO supersedes.
- **Rokoko Vision 3.0** — single-camera video → FBX, cloud; Starter free = 30 s/mo processing, FBX export, commercial use allowed per FAQ; Basic $10/mo annual = 600 s/mo + BVH.
- **Move One** — iPhone-based video mocap, paid.
- **FreeMoCap** — open-source (AGPL) multi-camera markerless capture, needs ≥2 cameras.
- **MetaHuman Animator** — free face-only capture (Epic).
- **Viggle / Wan-Animate** — video→character *appearance* animation (not skeleton); different problem, useful for 2D-ish loops.

## 3. Rigging, retargeting, pose plumbing

- **UniRig** — Tsinghua + Tripo, SIGGRAPH 2025 (TOG), arXiv 2504.12451. Autoregressive skeleton prediction + Bone-Point Cross Attention skin weights for *any* mesh, open source; successor **SkinTokens**. This is the free auto-rigger to try before hand-rolling.
- **Mixamo** — free Adobe account: auto-rig + a huge free animation library (FBX), humanoid only.
- **AccuRIG** — free auto-rigger (Reallusion); **Rigify** (Blender built-in); **Auto-Rig Pro** (paid, best Blender rig).
- **Retarget paths:**
  - Blender: Rokoko Studio Live / Rokoko add-on, "Retarget" add-ons, or manual constraints.
  - UE5: IK Rig + IK Retargeter (best-in-class, free).
  - Unity: Humanoid Avatar + Mecanim (free).
  - VRM: VRM 1.0 humanoid mapping (three-vrm / UniVRM) — retarget between VRM models with `VRMPose`/humanoid API.
- **Pose libraries:** Blender pose library asset browser; Cascadeur's pose library; DesignDoll / JustSketchMe / Magic Poser for fast 3D pose mockups (free tiers).

## 4. Keyframe + AI posing tools

- **Cascadeur 2026.2** (Nekki; Aug 2026) — the SOTA "AI-assisted keyframing" tool:
  - AutoPosing (physical pose correctness), AutoPhysics (trajectory/balance), AI inbetweening, Motion Generation, animation layers (alpha), easing, BVH import for mocap clean-up, retrained AI models, a simple **MCP server** so an assistant can drive it.
  - Free tier: full toolset but non-commercial and saves only `.casc`; **Indie** $8/mo annual ($19/mo) exports FBX/DAE/USD/glTF for revenue < $100k/yr; Pro $33–49/mo unlimited.
  - Verdict: the cheapest quality jump for hand-keyed action; the free tier is a demo unless you live in `.casc`.
- Blender + Physics/IK constraints: free, slower; pair with the jiggle add-ons from `07_THREEJS_BLENDER.md`.

## 5. Datasets / benchmarks to evaluate against

- AMASS (SMPL mocap), Motion-X (video-text-motion), BABEL (text labels), HumanML3D (263-dim benchmark), **BONES-SEED** (open 288 h mocap, Kimodo-SEED training set), 3DB's pose/appearance evaluation set.

## 6. Recommended free-first pipeline for a gacha character

1. **Reference** — single key pose: SAM 3D Body (image → MHR/SMPL mesh); reference motion: GVHMR (open, any video) or Rokoko Vision Starter (30 s/mo free, clean FBX).
2. **Generate** — text emotes/dances: HY-Motion 1.0 (or Rokoko Create free); constrained shot (hit a pose/landmark): Kimodo.
   - Both are GPU models — on this 2-vCPU VM use the HF Spaces, or run on a GPU box.
3. **Rig** — UniRig for arbitrary meshes, or Mixamo/AccuRIG for humanoids; refine in Blender (Rigify).
4. **Retarget** — UE5 IK Retargeter (if UE) or Blender Rokoko/constraints; target your game skeleton.
5. **Polish** — Cascadeur (Indie if commercial) or Blender; clean foot contact, loop seams.
6. **Bake** — glTF keyframes, or VRM with spring bones (see `07_THREEJS_BLENDER.md`); layer jiggle from `02_ARCHITECTURE.md`.

## 7. Licensing watch-list

- HY-Motion 1.0: Tencent Hunyuan Community License — check commercial terms.
- Kimodo: NVIDIA Open Model License; RP-v1.2 commercial-ready, some variants research-only.
- GENMO: check repo license before shipping.
- SAM 3D Body / MHR: Meta open-source releases — check repo LICENSE.
- UniRig: open source (check repo license).
- Cascadeur Free: non-commercial, `.casc` only. Rokoko Starter: 30 s/mo, commercial use allowed per FAQ.
