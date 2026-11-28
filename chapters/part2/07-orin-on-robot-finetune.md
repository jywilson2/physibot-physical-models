# Part 2 · Chapter 07 — Orin Nano on-robot fine-tuning

> **License:** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).  
> **Hardware:** **AgileX Limo Pro + NVIDIA Jetson Orin Nano** (after P2-06 gate).  
> **Lab sketch:** [`labs/part2/04-limo-on-robot-finetune/`](../../labs/part2/04-limo-on-robot-finetune/).  
> **Maps from classical:** adapts Ch. 12 — deploy **plus** on-robot fine-tuning; not Nav2-goal-only.

## Learning outcomes

1. Deploy the sim-validated world-model / planner stack onto the Orin Nano course image.
2. Run a supervised fine-tune loop (collect → update → evaluate) under lab safety rules.
3. Budget Orin CPU/GPU for drivers + inference + light **RSSM-head** training (Sparks remain heavy pretrain).
4. Compare pre- vs post-fine-tune metrics on the same physical course.

## 7.1 Fine-tune is in-scope

Locked decision: **on-robot fine-tuning allowed**; no hard student GPU-time caps. That does **not** mean unsupervised overnight training on a busy hallway. Staff still set booking windows, e-stop ownership, and artifact paths ([`docs/adaptation-notes/limo.md`](../../docs/adaptation-notes/limo.md)).

## 7.2 Pedagogical defaults (locked 2026-11-28)

| Knob | Default | Why |
|------|---------|-----|
| Updated modules | **Dynamics / RSSM head only** | Safer on Orin Nano; less catastrophic forgetting; matches physical-models pedagogy |
| Encoder | **Frozen** by default | Optional **light** encoder adaptation only if the lab documents a measured sim→real gap |
| MPPI-in-latent planner | **Frozen** during fine-tune | Keep planning costs / sampling stable while dynamics adapt |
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

## Pedagogical defaults (sketch)

- Secrets / SSIDs stay on LMS, not git.
- Heavy pretrain / large batch jobs stay on DGX Sparks (P2-08), not Orin.
