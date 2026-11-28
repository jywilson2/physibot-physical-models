# Lab P2-02 — Learned occupancy / neural mapping (sketch)

**Chapters:** Part 2 · 03  
**Hardware:** simulation  
**Status:** outline only — first-class lab outcome for Part 2

## Goal

Produce a **BEV occupancy grid logits** artifact from sim trajectories (and/or
RSSM latents from Lab P2-01). Height-aware 3D occ may project into BEV. The map
must be queryable by **MPPI-in-latent** (Lab P2-03). Pure implicit NeRF is
**not** the lab default.

## Prefer adapting

- Isaac Lab perception / occupancy-style examples when available for the pin
- Sim ground-truth occupancy from the course stub / Gazebo worlds as supervision
- Classical map frame conventions (`map` / `odom` / `base_link`) for overlays

## Student path (sketch)

1. Collect or replay a sim trajectory with known free/occupied labels.
2. Train or fit a teaching-scale **BEV occupancy logits** head.
3. Export map artifact + evaluation (precision/recall or IoU; safety-weighted).
4. Visualize overlay vs. classical occupancy for contrast (optional).

## Acceptance (sketch)

- [ ] Reproducible BEV logits artifact + metric dump.
- [ ] Written note on false-free vs. false-occupied asymmetry.
- [ ] Explicitly **not** graded as “run slam_toolbox” (that remains classical Lab 08).
