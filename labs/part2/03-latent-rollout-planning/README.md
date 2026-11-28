# Lab P2-03 — Planning via latent rollout (sketch)

**Chapters:** Part 2 · 04–05  
**Hardware:** simulation  
**Status:** outline only — replaces Nav2 as this track’s navigator

## Goal

Given an RSSM checkpoint (Lab P2-01) and **BEV occupancy logits** (Lab P2-02),
plan to a pose goal with **MPPI-in-latent** and emit `/cmd_vel` (or a short
trajectory) to the course diff-drive sim.

## Prefer adapting

- Course sim bringup: `sim_diff_drive.launch.py` / description stack (no Nav2 profile required)
- Nav2 MPPI docs for sampling / cost **vocabulary** — runtime is latent MPPI, not Nav2
- Isaac Lab evaluation loops for imagined rollouts

## Student path (sketch)

1. Load frozen RSSM + BEV map head.
2. Implement receding-horizon **MPPI-in-latent** sampling (stub OK this pass).
3. Score rollouts with goal cost + BEV occupancy collision proxy.
4. Close the loop in sim; log success rate and interventions (keyboard e-stop).

## Acceptance (sketch)

- [ ] Goal reach demo in sim without `nav2.launch.py`.
- [ ] Failure analysis when the BEV map is wrong.
- [ ] Footprint / speed clamps documented.
