# Part 2 · Chapter 07 — Orin Nano on-robot fine-tuning

> **License:** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).  
> **Hardware:** **AgileX Limo Pro + stock Jetson Orin Nano** (the module shipped with the robot). After P2-06 gate.  
> **Lab sketch:** [`labs/part2/04-limo-on-robot-finetune/`](../../labs/part2/04-limo-on-robot-finetune/).  
> **Maps from classical:** adapts Ch. 12 — deploy **plus** on-robot fine-tuning; not Nav2-goal-only.

## Learning outcomes

1. Deploy the sim-validated world-model / planner stack onto the **stock** Orin Nano course image.
2. Run a supervised fine-tune loop (collect → update → evaluate) under lab safety rules.
3. Budget Orin CPU/GPU for drivers + inference + light **RSSM-head** training (Sparks remain heavy pretrain).
4. Compare pre- vs post-fine-tune metrics on the same physical course.

## 7.1 Fine-tune is in-scope (stock Orin Nano)

Locked decision: **on-robot fine-tuning allowed**; no hard student GPU-time caps. That does **not** mean unsupervised overnight training on a busy hallway. Staff still set booking windows, e-stop ownership, and artifact paths ([`docs/adaptation-notes/limo.md`](../../docs/adaptation-notes/limo.md)).

**Assumed compute:** only the **default Jetson Orin Nano included with the Limo Pro**.[^fn-jetson-orin] Do not silently assume Orin NX or other modules. Course conclusion: stock Nano is **sufficient** for Q5 fine-tune defaults; a hardware upgrade is **not required**. Heavy DreamerV3-class[^fn-dreamerv3] pretrain stays on Sparks (P2-08).[^fn-spark-isaac] Optional Super/NX notes are reference-only in the Limo adaptation note.

## 7.2 Pedagogical defaults (locked 2026-11-28)

| Knob | Default | Why |
|------|---------|-----|
| On-robot compute | **Stock Limo Orin Nano** | Only assumed hardware; no Super/NX required |
| Updated modules | **Dynamics / RSSM head only** | Safer on stock Orin Nano; less catastrophic forgetting; matches physical-models pedagogy |
| Encoder | **Frozen** by default | Optional **light** encoder adaptation only if the lab documents a measured sim→real gap |
| MPPI-in-latent planner | **Frozen** during fine-tune[^fn-mppi-williams2017] | Keep planning costs / sampling stable while dynamics adapt |
| Max supervised on-robot session | **30 minutes** | Ops / battery / safety envelope — **not** a GPU pedagogy cap |

Progression: teleop → frozen inference → ≤30 min fine-tune → supervised eval → rollback check.

## 7.3 Section skeleton (to expand)

| § | Working title | Notes |
|---|----------------|-------|
| 7.3 | Image + bringup | Reuse classical Orin pins; overlay learned-nav nodes |
| 7.4 | Inference vs. fine-tune modes | Enforce frozen planner + default frozen encoder |
| 7.5 | Data capture | Bags, privilege, PII-free lab floors |
| 7.6 | Rollback | How to revert to last good checkpoint |

## 7.4 Exercises (sketch)

1. Write a fine-tune runbook with abort criteria (collision near-miss, thermal throttle, DDS loss) and a hard **30-minute** stop.
2. Estimate Orin memory for teaching-scale RSSM-head updates; list what stays on Spark if OOM.

[^fn-jetson-orin]: NVIDIA Jetson Orin (stock Orin Nano on Limo Pro); see [Bibliography: Jetson Orin](#bib-jetson-orin).
[^fn-dreamerv3]: DreamerV3 world model (course RSSM family); see [Bibliography: DreamerV3](#bib-dreamerv3).
[^fn-spark-isaac]: NVIDIA DGX Spark Isaac Lab/Sim playbook; see [Bibliography: Spark Isaac](#bib-spark-isaac).
[^fn-mppi-williams2017]: Information-theoretic MPPI (sampling-based MPC); see [Bibliography: Williams MPPI](#bib-mppi-williams2017).

## Pedagogical defaults (sketch)

- Secrets / SSIDs stay on LMS, not git.
- Heavy pretrain / large batch jobs stay on DGX Sparks (P2-08), not Orin.
