# Part 2 · Chapter 03 — Learned occupancy & neural mapping

> **License:** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).  
> **Hardware:** simulation.  
> **Lab sketch:** [`labs/part2/02-neural-mapping/`](../../labs/part2/02-neural-mapping/).  
> **Maps from classical:** **replaces** Ch. 08 mapping / SLAM as the primary map story for this track. Classical occupancy + slam_toolbox remain on the Nav2 track.

## Learning outcomes

1. Explain **BEV occupancy grid logits**[^fn-occworld] as a first-class navigation product (not a visualization side quest).
2. Contrast classical laser SLAM occupancy grids with learned BEV logits (and optional height-aware 3D→BEV projection).
3. Produce (or load) a course-format BEV occupancy artifact usable by **MPPI-in-latent** (P2-05).
4. State failure modes (hallucinated free space, topology errors) and how to evaluate them in sim.

## 3.1 Why maps still matter

World-model rollouts need somewhere to put “obstacle” and “goal.” Part 2 does **not** throw away maps; it changes how maps are **built and queried**. The **locked teaching default** is **BEV occupancy grid logits** (not pure implicit NeRF); OccWorld-style occupancy forecasting[^fn-occworld-detail] motivates treating dense occupancy as a rollable scene state:

- A decoder / map head \(m = h_\eta(z)\) producing BEV logits over latents, and/or
- A BEV network trained jointly or alternately with the RSSM,
- Optional height-aware 3D occupancy that **projects into BEV** for planner queries.

## 3.2 First-class lab outcome

Locked decision: neural / learned occupancy is a **graded lab deliverable**. Students should leave Lab 2 with a reproducible artifact (checkpoint + metadata + sim screenshot / metric dump), even if weights are teaching-scale.

## 3.3 Section skeleton (to expand)

| § | Working title | Notes |
|---|----------------|-------|
| 3.3 | Representations | **BEV occupancy grid logits** (default); 3D→BEV projection; why not NeRF-first |
| 3.4 | Supervision | Pseudo-labels from sim ground truth vs. self-supervised |
| 3.5 | Query API for planners | How **MPPI-in-latent** scores collision / free space in BEV |
| 3.6 | Comparison table | vs. Ch. 08 slam_toolbox / occupancy grid |

## 3.4 Exercises (sketch)

1. Write a one-page comparison: classical `map` → `costmap_2d` vs. learned occupancy query in a rollout loop.
2. Design a sim metric that penalizes false-free cells more than false-occupied (safety asymmetry).

[^fn-occworld]: OccWorld occupancy world model (neural map inspiration); see [Bibliography: OccWorld](#bib-occworld).
[^fn-occworld-detail]: OccWorld occupancy world model (neural map inspiration); see [Bibliography: OccWorld](#bib-occworld).

## Pedagogical defaults (sketch)

- Teaching default representation: **BEV occupancy grid logits** (locked 2026-11-28).
- Keep Humble + course TF conventions (`map` / `odom` / `base_link`) even when the map is neural.
