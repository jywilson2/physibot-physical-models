# Adaptation: NVIDIA Isaac Lab

## Intent

Use Isaac Lab for learning / physics-heavy labs. Bridge to ROS 2 via the
official Lab **`ros2` Docker profile**, which installs **ROS 2 Humble**.

## Course pin (term baseline)

| Field | Value |
|-------|-------|
| **Release tag** | **`v3.0.0`** (GA) — kept after Spark + ROS review (2026-11-28) |
| GitHub | https://github.com/isaac-sim/IsaacLab/releases/tag/v3.0.0 |
| Docs | https://isaac-sim.github.io/IsaacLab/v3.0.0/source/isaaclab/installation.html |
| Clone | `git clone --branch v3.0.0 --depth 1 https://github.com/isaac-sim/IsaacLab.git` |
| ROS 2 profile | `ros2` → `Dockerfile.ros2` installs **Humble** |
| **Spark ops revision** | NVIDIA playbook: Isaac Sim `v6.2.0` + Lab `release/3.0.0` @ **`4b081ff69eee56bb65137b762f2d265eb92ec36e`** ([Spark Isaac setup](https://build.nvidia.com/spark/isaac)) |

### Why `v3.0.0` (not `v2.3.x`)

1. **DGX Spark:** Current NVIDIA Spark playbook targets **Isaac Lab 3.0** + Sim 6.2. GA docs list Linux aarch64 / DGX Spark support and limitations. `v2.3.0` first added Spark, but the maintained Spark path is Lab 3.0.
2. **ROS 2:** Official `ros2` profile documents **Humble** on `v3.0.0`. Beta-era “ROS2 Docker broken under Python 3.11” issues are not the GA baseline (Python 3.12).
3. **Course alignment:** Everyday Compose ROS stays Humble; one Lab pin for classical Ch. 10 and Part 2.

Re-verify the Spark commit vs. annotated tag each term.

## Evidence

- [Isaac Lab installation (v3.0.0)](https://isaac-sim.github.io/IsaacLab/v3.0.0/source/isaaclab/installation.html) —
  *“`ros2` … The `base` image plus ROS 2 Humble”*; aarch64 / DGX Spark section.
- [Isaac Lab `v3.0.0` release](https://github.com/isaac-sim/IsaacLab/releases/tag/v3.0.0).
- [NVIDIA Isaac Lab installation hub](https://docs.nvidia.com/isaaclab/isaac-lab/installation).
- [DGX Spark — Set Up Isaac Sim and Isaac Lab](https://build.nvidia.com/spark/isaac) (Lab 3.0 + sample `Isaac-Velocity-Rough-H1`).
- [Spark troubleshooting](https://build.nvidia.com/spark/isaac/troubleshooting).

Student procedure: [`labs/10-isaac-lab/README.md`](../../labs/10-isaac-lab/README.md).  
Part 2 overlay: [`learned-navigation.md`](learned-navigation.md).

## Upstream examples on `v3.0.0` (adapt, don’t invent)

| Role | Concrete name / path |
|------|----------------------|
| RL smoke | Gym **`Isaac-Cartpole`** / **`Isaac-Cartpole-Direct`** — `source/isaaclab_tasks/isaaclab_tasks/core/cartpole/` |
| RSL-RL train backend | `source/isaaclab_rl/isaaclab_rl/entrypoints/backends/train_rsl_rl.py` |
| Spark smoke | Gym **`Isaac-Velocity-Rough-H1`** — `source/isaaclab_tasks/.../velocity/config/h1/` |
| Wheeled / diff-drive | **No first-party Limo/Jetbot gym ID on this tag.** Adapt Isaac Sim Jetbot script `standalone_examples/api/isaacsim.robot_motion.controllers/differential_drive.py` + Lab external-task template (`tools/template` / [build-your-own project](https://docs.nvidia.com/isaaclab/developer-tools/build-your-own-project-or-task)). |
| World-model (Part 2) | No DreamerV3 gym ID upstream. Course overlays DreamerV3-class RSSM on the RSL-RL train path; see Part 2 notes. |

List envs: `scripts/environments/list_envs.py` / Lab CLI `list_envs`.

## Course overlay plan

1. Student day-to-day ROS work: `docker/compose.yaml` Humble image (this repo).
2. Isaac Lab labs: follow upstream `container.py` / Compose profiles; mount
   `code/ros2_ws` read-only as documented in Lab 10.
3. DGX Spark (Ch. 13 / Part 2): same **`v3.0.0`** line; use Spark playbook commit when building on Spark; **Orin Nano** is deploy / light fine-tune (not full Lab pretrain).
4. Adapt wheeled examples via Jetbot/diff-drive + external task — do not invent a full Lab task suite from scratch.

## Open items

- [x] Pin Isaac Lab release tag compatible with lab drivers → **`v3.0.0`** (Spark+ROS locked)
- [x] Record concrete upstream example names / paths for Part 2 Q4
- [ ] Note any new ROS2 image known issues from Lab release notes each term
- [x] Decide Gazebo vs. Isaac Sim for Chapters 03–09: **course stub sim + Nav2 first**; Isaac Lab focus from Ch. 10 / Part 2
- [x] Document mount of `code/ros2_ws` into Lab containers (Lab 10 README)
