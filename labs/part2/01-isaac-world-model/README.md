# Lab P2-01 — Isaac Lab world-model training (sketch)

**Chapters:** Part 2 · 01–02  
**Hardware:** simulation (GPU recommended; Spark optional)  
**License (ops text):** Apache-2.0 course ops; narrative CC BY-NC 4.0  
**Status:** outline only — no full training code in this pass

## Goal

Stand up Isaac Lab (pinned tag in `STATUS.md`, **`v3.0.0`** — kept for Spark + ROS)
with the official **`ros2`** / Humble profile and adapt upstream examples into a
**DreamerV3-class RSSM** training loop (DreamerNav-style: depth + local occupancy
→ RSSM). Deliver a teaching-scale checkpoint and logged prediction metrics.
Household / indoor effectiveness is the priority.

## Prefer adapting (concrete on `v3.0.0`)

- NVIDIA Isaac Lab Docker / `container.py` workflows ([adaptation notes](../../../docs/adaptation-notes/isaac-lab.md))
- RL smoke: Gym **`Isaac-Cartpole`** via RSL-RL train backend `source/isaaclab_rl/.../train_rsl_rl.py`
- Spark smoke: Gym **`Isaac-Velocity-Rough-H1`** ([Spark playbook](https://build.nvidia.com/spark/isaac))
- Wheeled / diff-drive: Isaac Sim Jetbot `differential_drive.py` + Lab external-task template (no Limo gym ID on this tag)
- Course mount pattern from classical [`labs/10-isaac-lab/`](../../10-isaac-lab/)

## Student path (sketch)

1. Verify pin + pull Lab image / clone tag per adaptation notes (Spark: playbook commit if building on Spark).
2. Smoke: `Isaac-Cartpole` (and on Spark, `Isaac-Velocity-Rough-H1`).
3. Scaffold / adapt a wheeled task from Jetbot + external template; enable stub RSSM loss — **implementation later**.
4. Export checkpoint + metrics JSON to the course artifact layout (not git).

## Acceptance (sketch)

- [ ] Documented commands reproduce a short train step on Lab hardware or Spark.
- [ ] Artifact IDs recorded in the lab handin template (LMS).
- [ ] No Nav2 runtime required.
