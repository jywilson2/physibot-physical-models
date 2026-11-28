# Adaptation: learned navigation (Part 2 sketch)

## Intent

Alternate Part 2 replaces the classical **AMCL → SLAM → Nav2** runtime arc with:

1. **DreamerV3-class RSSM** world-model training (Isaac Lab; DreamerNav-style: depth + local occupancy → RSSM),
2. **BEV occupancy grid logits** as the neural map (first-class lab; height-aware 3D occ may project to BEV),
3. **MPPI-in-latent** planning (Nav2 MPPI vocabulary continuity),
4. **On-robot fine-tuning** on Limo Pro / Orin Nano (Sparks for heavy jobs).

Priority for the WM choice: **household / indoor wheeled effectiveness**; stand-alone trainability is secondary.

Classical Nav2 adaptation notes ([`nav2.md`](nav2.md)) remain for the other track. Cohort model: **second track** with skip guidance (required Ch. 01–06) — see [`chapters/part2/00-outline.md`](../../chapters/part2/00-outline.md).

## Locked teaching stack (2026-11-28)

| Layer | Course default |
|-------|----------------|
| World model | DreamerV3-class RSSM |
| Neural map | BEV occupancy grid logits |
| Planner | MPPI-in-latent |
| Export path | Separate Quarto now; **eventually append** to main textbook PDF |

## Prefer adapting (do not greenfield)

| Layer | Upstream starting points |
|-------|--------------------------|
| Training | Isaac Lab pin in [`isaac-lab.md`](isaac-lab.md) (`v3.0.0`, Humble `ros2` profile); adapt RSSM / imagination-style examples when named |
| Robot / drivers | AgileX [`limo_ros2` humble](limo.md) @ course SHA |
| Everyday ROS sim | `physibot_bringup` `description` / `sim_diff_drive` (no Nav2 profile required) |
| Planner vocabulary | Nav2 MPPI docs for sampling / cost language only — runtime is **not** Nav2 |
| Deploy | Classical Orin lab checklist; overlay learned-nav nodes later |

## Non-goals this sketch pass

- Vendoring large model weights or full training pipelines.
- Deleting Nav2 packages from `code/` / `labs/07`–`09`.
- Pinning exact Isaac Lab example names before professor answers STATUS Q4.

## Still open (see `STATUS.md`)

- Q4 — Exact Isaac Lab `v3.0.0` example / tutorial names for this stack.
- Q5 — Orin fine-tune scope (which heads) and supervised session length.
- Q8 — Capstone rubric weights (draft placeholder 30/25/20/15/10).
