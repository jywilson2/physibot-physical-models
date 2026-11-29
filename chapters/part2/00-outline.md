# PhysiBot Part 2 — Learned navigation (alternate track)

> **License:** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) (see `chapters/LICENSE`).  
> **Status:** **Sketch** — narrative spine and lab sequence; teaching-stack defaults locked 2026-11-28. No production training pipelines yet.  
> **Branch:** `learned_navigation` (addition to the textbook; classical Part 1 + Nav2 path remains on `main`).

## What this Part 2 is

An **alternate navigation arc** that replaces the classical **AMCL → SLAM / occupancy → Nav2** sequence with a **latent world-model** stack: train a **DreamerV3-class RSSM**[^fn-dreamerv3] in Isaac Lab (DreamerNav-style:[^fn-dreamernav] depth + local occupancy → RSSM), build **BEV occupancy grid logits**[^fn-occworld] as the neural map, plan with **MPPI-in-latent**[^fn-mppi-williams2017][^fn-nav2-mppi], then **fine-tune on the AgileX Limo Pro** using the **stock Jetson Orin Nano** (heavy pretrain on DGX Sparks). Sim-first still applies; GPU time is **not** hard-capped for students.

This Part 2 is a **second track** that **sits as an addition** beside the existing textbook. It does **not** delete or globally rewrite Chapters 07–09 on `main`. Cohorts may run the classical Nav2 track, this learned-nav track, or both as staff assign.

### Locked teaching stack (2026-11-28)

| Layer | Default |
|-------|---------|
| World model | **DreamerV3-class RSSM**[^fn-dreamer-rssm] (household / indoor wheeled effectiveness first; stand-alone trainability secondary) |
| Neural map | **BEV occupancy grid logits** (height-aware 3D occ may project to BEV; not pure NeRF) |
| Planner | **MPPI-in-latent** (Nav2 MPPI vocabulary continuity) |
| Export | Separate Quarto now (`textbook/physibot-part2.qmd`); **eventually append** into the main textbook PDF |

## Part 1 → Part 2 skip map

Use this when the cohort runs Part 2 as the **second track** after the shared foundation.

| Part 1 chapters | Jumping to Part 2 |
|-----------------|-------------------|
| **01–06** (Docker, lin-alg, kinematics, dynamics / AI physical models, sensing, estimation) | **Required** — complete before P2-01 |
| **07–09** (AMCL, SLAM/occupancy, Nav2) | **Skip** the classical labs/runtime; replaced by P2-03–P2-05 |
| **10–14** (Isaac late, sim-to-real, Orin Nav2 deploy, Spark, Nav2-centric capstone) | **Skip** Nav2-centric versions; use P2-01–P2-02 / P2-06–P2-09 instead |
| Optional | **Contrast skim** of classical 07–09 vocabulary only (particles, costmaps, behavior trees) — no requirement to run Labs 07–09 |

```text
Ch. 01–06 (shared)
        │
        ├──── classical track ──► Ch. 07–14 (AMCL / SLAM / Nav2 / …)
        │
        └──── Part 2 track ─────► P2-01 … P2-09
                                  (skip classical 07–09 and Nav2-centric 10–14)
```

## Shared foundation (unchanged)

Students still complete **Part 1 classical physical models** before branching:

| Ch | Theme | Role for Part 2 |
|----|-------|-----------------|
| 01 | Welcome + Docker | Same containers / Humble pin |
| 02 | Linear algebra refresh | Frames, transforms for latent ↔ body / BEV |
| 03 | Mobile robot kinematics | Diff-drive / unicycle priors |
| 04 | Dynamics + AI physical models | \(f_\theta + g_\phi\) vocabulary for RSSM dynamics |
| 05 | Sensing + observation models | Depth / occupancy inputs to the encoder |
| 06 | Estimation fundamentals | Bayes / filters as contrast to latent belief |

ROS 2 **Humble** and Isaac Lab **`v3.0.0`** pins match Part 1 (`STATUS.md`).

## What this track replaces vs keeps

| Classical (Part 1 mid-course) | Learned-nav Part 2 | Notes |
|-------------------------------|--------------------|-------|
| Ch. 07 AMCL / particle localization | **P2-04** Latent state & localization | Latent belief / encoder pose; AMCL optional contrast only |
| Ch. 08 Occupancy mapping / SLAM | **P2-03** Learned occupancy / neural mapping | **BEV occupancy grid logits** — first-class lab |
| Ch. 09 Nav2 (planner + DWB + BT) | **P2-05** Planning via latent rollout | **MPPI-in-latent** — **not** a Nav2 residual add-on |
| Ch. 10 Isaac Lab intro (late) | **P2-01–P2-02** World models + Isaac Lab training | DreamerV3-class RSSM; Isaac Lab moves **earlier** |
| Ch. 11 Sim-to-real | **P2-06** Sim-to-real for learned nav | Same gap taxonomy; metrics for RSSM / BEV / MPPI |
| Ch. 12 Orin deploy (Nav2 on robot) | **P2-07** On-robot fine-tuning | Deploy **and** fine-tune; no GPU-time hard caps |
| Ch. 13 DGX Spark training | **P2-08** World-model scale on Sparks | Same shared-instrument rules; larger RSSM runs |
| Ch. 14 Capstone (Nav2 options) | **P2-09** Learned-nav capstone | Capstone options rewritten for WM stack |

**Stays shared:** Docker workflow, URDF / frames, kinematics and dynamics language, Humble + Lab pins, Limo Pro hardware story, Spark booking principles, safety / `ROS_DOMAIN_ID` / e-stop.

## Part 2 chapter list (sketch)

| # | File | Title | Hardware |
|---|------|-------|----------|
| P2-01 | `01-latent-world-models.md` | Latent world models for navigation | Sim |
| P2-02 | `02-isaac-lab-world-model-training.md` | Isaac Lab world-model training | Sim / Spark |
| P2-03 | `03-learned-occupancy-neural-mapping.md` | Learned occupancy & neural mapping | Sim |
| P2-04 | `04-latent-state-and-localization.md` | Latent state & localization | Sim |
| P2-05 | `05-planning-via-latent-rollout.md` | Planning via latent rollout | Sim |
| P2-06 | `06-sim-to-real-learned-nav.md` | Sim-to-real for learned navigation | Sim → lab |
| P2-07 | `07-orin-on-robot-finetune.md` | Orin Nano on-robot fine-tuning | **Limo + stock Orin Nano** |
| P2-08 | `08-dgx-spark-world-model-scale.md` | DGX Spark world-model scale | **Lab Sparks** |
| P2-09 | `09-capstone-learned-navigation.md` | Capstone: learned navigation | Lab as assigned |

## Lab sequence (sketch)

Prefer adapting existing Isaac Lab / ROS 2 Humble / Limo examples over greenfield stacks. Full training code is a **later** pass.

| Lab | Directory | Ties to | Outcome |
|-----|-----------|---------|---------|
| 1 | [`labs/part2/01-isaac-world-model/`](../../labs/part2/01-isaac-world-model/) | P2-01–02 | Train / run a DreamerV3-class RSSM stub in Isaac Lab |
| 2 | [`labs/part2/02-neural-mapping/`](../../labs/part2/02-neural-mapping/) | P2-03 | Produce **BEV occupancy grid logits** artifact |
| 3 | [`labs/part2/03-latent-rollout-planning/`](../../labs/part2/03-latent-rollout-planning/) | P2-04–05 | **MPPI-in-latent** → `cmd_vel` |
| 4 | [`labs/part2/04-limo-on-robot-finetune/`](../../labs/part2/04-limo-on-robot-finetune/) | P2-06–07 | On-robot fine-tune (sim gate first) |

## How to read with Part 1

1. Complete Chapters **01–06** (required shared foundation).
2. Enter this Part 2 track (**skip** classical 07–09 and Nav2-centric 10–14), **or** stay on classical **07–14**, **or** survey both if staff assign a comparison project.
3. Export today: [`textbook/physibot-part2.qmd`](../../textbook/physibot-part2.qmd). **Later:** append Part 2 chapters into the main textbook PDF build (`physibot.qmd` / Pandoc list).

## Non-goals of this sketch pass

- Shipping trained policy weights or a full student GPU cluster playbook.
- Removing Nav2 packages / labs from the classical tree.
- Claiming first-party DreamerV3 or Limo gym tasks exist on the Lab pin (adapt Cartpole / H1 / Jetbot + course RSSM overlay instead).

[^fn-dreamerv3]: DreamerV3 world model (course RSSM family); see [Bibliography: DreamerV3](#bib-dreamerv3).
[^fn-dreamernav]: DreamerNav-style indoor world-model navigation; see [Bibliography: DreamerNav](#bib-dreamernav).
[^fn-occworld]: OccWorld occupancy world model (neural map inspiration); see [Bibliography: OccWorld](#bib-occworld).
[^fn-mppi-williams2017]: Information-theoretic MPPI (sampling-based MPC); see [Bibliography: Williams MPPI](#bib-mppi-williams2017).
[^fn-nav2-mppi]: Nav2 MPPI controller configuration (sampling vocabulary); see [Bibliography: Nav2 MPPI](#bib-nav2-mppi).
[^fn-dreamer-rssm]: Dreamer RSSM and latent imagination; see [Bibliography: Dreamer RSSM](#bib-dreamer-rssm).

## Bibliography

Shared course references (footnotes link here): [`../bibliography.md`](../bibliography.md).
