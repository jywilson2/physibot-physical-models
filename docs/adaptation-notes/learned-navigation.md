# Adaptation: learned navigation (Part 2 sketch)

## Intent

Alternate Part 2 replaces the classical **AMCL → SLAM → Nav2** runtime arc with:

1. **DreamerV3-class RSSM** world-model training (Isaac Lab; DreamerNav-style: depth + local occupancy → RSSM),
2. **BEV occupancy grid logits** as the neural map (first-class lab; height-aware 3D occ may project to BEV),
3. **MPPI-in-latent** planning (Nav2 MPPI vocabulary continuity),
4. **On-robot fine-tuning** on Limo Pro + **stock Jetson Orin Nano** (Sparks for heavy jobs).

Priority for the WM choice: **household / indoor wheeled effectiveness**; stand-alone trainability is secondary.

Classical Nav2 adaptation notes ([`nav2.md`](nav2.md)) remain for the other track. Cohort model: **second track** with skip guidance (required Ch. 01–06) — see [`chapters/part2/00-outline.md`](../../chapters/part2/00-outline.md).

## Locked teaching stack (2026-11-28)

| Layer | Course default |
|-------|----------------|
| World model | DreamerV3-class RSSM |
| Neural map | BEV occupancy grid logits |
| Planner | MPPI-in-latent |
| Isaac Lab | **`v3.0.0`** + Humble `ros2` (kept for Spark + ROS; see [`isaac-lab.md`](isaac-lab.md)) |
| Orin hardware | **Stock Limo Orin Nano only** (upgrade not required; see [`limo.md`](limo.md)) |
| Orin fine-tune | **RSSM / dynamics head only**; planner frozen; **≤ 30 min** supervised session |
| Capstone rubric | **30 / 25 / 20 / 15 / 10** |
| Export path | Separate Quarto now; **eventually append** to main textbook PDF |

## Prefer adapting (do not greenfield)

| Layer | Upstream starting points |
|-------|--------------------------|
| Training / pin | [`isaac-lab.md`](isaac-lab.md) — tag **`v3.0.0`**, Humble `ros2` |
| RL smoke | Gym **`Isaac-Cartpole`**; RSL-RL backend `source/isaaclab_rl/.../train_rsl_rl.py` |
| Spark smoke | Gym **`Isaac-Velocity-Rough-H1`** ([Spark playbook](https://build.nvidia.com/spark/isaac)) |
| Wheeled / diff-drive | Isaac Sim Jetbot `differential_drive.py`; Lab external-task template — **no Limo gym ID on `v3.0.0`** |
| World-model | Course RSSM overlay on Lab RSL-RL train path (no DreamerV3 gym ID upstream) |
| Robot / drivers | AgileX [`limo_ros2` humble](limo.md) @ course SHA |
| Everyday ROS sim | `physibot_bringup` `description` / `sim_diff_drive` (no Nav2 profile required) |
| Planner vocabulary | Nav2 MPPI docs for sampling / cost language only — runtime is **not** Nav2 |
| Deploy / fine-tune | Classical Orin checklist; fine-tune defaults in P2-07 / Lab P2-04 |

## Orin fine-tune defaults (locked)

| Knob | Default |
|------|---------|
| Compute | **Stock Jetson Orin Nano** shipped with Limo Pro — do not assume NX/Super |
| Updated modules | **Dynamics / RSSM head only** |
| Encoder | Frozen unless lab documents a measured sim→real gap justifying light adaptation |
| MPPI-in-latent planner | **Frozen** during on-robot fine-tune |
| Max supervised session | **30 minutes** (ops / battery / safety — not a GPU pedagogy cap) |
| Mandatory Orin upgrade? | **No** — stock Nano is enough for this scope; pretrain on Spark |

## Non-goals this sketch pass

- Vendoring large model weights or full training pipelines.
- Deleting Nav2 packages from `code/` / `labs/07`–`09`.
- Claiming a first-party DreamerV3 or Limo gym task exists on the Lab pin.
