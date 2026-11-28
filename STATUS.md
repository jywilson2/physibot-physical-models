# PhysiBot — STATUS (professor review handoff)

**Phase:** Part 2 learned-navigation **sketch** on branch `learned_navigation` (addition to textbook; classical Nav2 track unchanged on `main`).  
**Last updated:** 2026-11-28  
**Active branch for this handoff:** `learned_navigation` (PR #7 → `main`; professor authorized merge)  
**Default / classical track:** `main`  

**Landed on main:** PR #1 (progressive labs), PR #2 (full textbook narrative), PR #3 (review packaging), PR #4 (labs STATUS), PR #5 (narrative STATUS), export refresh after #4/#5.  
**This branch:** Alternate **Part 2** outline + chapter stubs + lab sketches (no full training pipelines yet). Teaching-stack defaults **fully locked 2026-11-28** (Q1–Q8); **stock Limo Orin Nano** is the only assumed on-robot compute.

---

## Part 2 — learned navigation sketch (review now)

**Intent:** Full alternate Part 2 that can sit as an **addition** to the existing textbook. Latent world model + rollout planning **replaces** Nav2/AMCL/SLAM in *this* track only. Sim-first; on-robot fine-tuning allowed; **no hard GPU-time caps**. Cohort model: **second track** with skip guidance (required Ch. 01–06).

| Deliverable | Path | Status |
|-------------|------|--------|
| Part 2 outline + replace/keep + skip map | [`chapters/part2/00-outline.md`](chapters/part2/00-outline.md) | Sketch + locked defaults |
| Chapter stubs P2-01…P2-09 | [`chapters/part2/`](chapters/part2/) | Outline / learning outcomes |
| Lab sequence (4 labs) | [`labs/part2/`](labs/part2/) | Outline only |
| Adaptation note | [`docs/adaptation-notes/learned-navigation.md`](docs/adaptation-notes/learned-navigation.md) | Sketch + locked stack |
| Quarto book (Part 2 only for now) | [`textbook/physibot-part2.qmd`](textbook/physibot-part2.qmd) | Wired to stubs; **eventually append** to main PDF |
| Classical Ch. 01–14 / Nav2 labs | unchanged intent | Still the other track |

### Locked teaching stack (2026-11-28)

| # | Topic | Decision |
|---|-------|----------|
| 1 | World-model family | **DreamerV3-class RSSM** (DreamerNav-style: depth + local occupancy → RSSM). Priority: **household / indoor wheeled effectiveness**; stand-alone trainability secondary. |
| 2 | Neural map default | **BEV occupancy grid logits** (height-aware 3D occ may project into BEV). Not pure implicit NeRF as the lab default. |
| 3 | Rollout planner | **MPPI-in-latent** (Nav2 MPPI vocabulary continuity). |
| 4 | Isaac Lab pin + examples | Keep **`v3.0.0`** (GA). Best joint fit for **DGX Spark** + **ROS 2 Humble** (see rationale + example table below). |
| 5 | Orin fine-tune | Default: **dynamics / RSSM head only**; **MPPI-in-latent frozen**; optional light encoder adapt only if sim→real gap is documented. Max supervised on-robot session: **30 minutes** (ops/battery/safety — not a GPU pedagogy cap). Hardware: **stock Limo Pro Jetson Orin Nano only** — no Super/NX assumed; upgrade **not required** (see below). |
| 6 | Cohort scheduling | **Second track** + skip guidance: required Ch. 01–06; skip classical 07–09 and Nav2-centric 10–14 when jumping to Part 2; optional contrast skim of 07–09 vocab only. |
| 7 | Export packaging | **Eventually append** Part 2 into the main textbook PDF. Separate Quarto (`physibot-part2.qmd`) is the current sketch path; append into `physibot.qmd` / Pandoc chapter list in a later pass. |
| 8 | Capstone rubric | **Keep 30 / 25 / 20 / 15 / 10** (technical / neural map / reproducibility / safety / clarity). |

### Q4 — Isaac Lab pin rationale (Spark + ROS)

**Course pin remains `v3.0.0`** (not rolling back to `v2.3.x`).

| Criterion | Evidence |
|-----------|----------|
| **DGX Spark** | Official [NVIDIA Spark Isaac playbook](https://build.nvidia.com/spark/isaac) (updated 2026-10-14) pins **Isaac Lab 3.0** + Isaac Sim **v6.2.0** (ops revision `4b081ff69eee56bb65137b762f2d265eb92ec36e` on `release/3.0.0`). GA `v3.0.0` docs list **Linux aarch64 / DGX Spark** and Spark limitations ([installation](https://isaac-sim.github.io/IsaacLab/v3.0.0/source/isaaclab/installation.html)). `v2.3.0` introduced Spark, but the current Spark playbook targets Lab **3.0**. |
| **ROS 2** | `v3.0.0` official **`ros2`** Docker profile installs **Humble** ([installation](https://isaac-sim.github.io/IsaacLab/v3.0.0/source/isaaclab/installation.html)). Older beta “ROS2 Docker broken under Python 3.11” notes do not apply to GA Python 3.12 + documented Humble profile. |
| **Why not `v2.3.x`** | Fewer current Spark+ROS docs point there; course already aligned Humble/`ros2` to Lab 3.0. |

**Spark ops tip:** when building on Spark per NVIDIA’s playbook, prefer their pinned `release/3.0.0` commit above if it diverges from the annotated `v3.0.0` tag; re-verify each term. Student Docker day-to-day ROS remains this repo’s Humble Compose image.

#### Upstream examples / paths on `v3.0.0`

| Role | Name / path | Notes |
|------|-------------|-------|
| RL train smoke | Gym ID **`Isaac-Cartpole`** (also `Isaac-Cartpole-Direct`) | `source/isaaclab_tasks/.../core/cartpole/`; train via Lab CLI / `train --rl_library rsl_rl --task Isaac-Cartpole` |
| RL train entrypoint | `source/isaaclab_rl/isaaclab_rl/entrypoints/backends/train_rsl_rl.py` | First-party RSL-RL training loop on the pin |
| Spark RL sample | Gym ID **`Isaac-Velocity-Rough-H1`** | Named in [Spark playbook](https://build.nvidia.com/spark/isaac) + registered under `.../velocity/config/h1/` |
| Wheeled / diff-drive | **No first-party Limo/Jetbot gym task on `v3.0.0` tag** | Adapt: Isaac Sim Jetbot diff-drive script `standalone_examples/api/isaacsim.robot_motion.controllers/differential_drive.py`; Lab external-task template (`tools/template` / [build-your-own project](https://docs.nvidia.com/isaaclab/developer-tools/build-your-own-project-or-task)); Jetbot RL walkthrough on Lab docs (main / older trees) as pedagogy only |
| World-model loop | **Course overlay** (DreamerV3-class RSSM) | No DreamerV3 / DreamerNav gym ID upstream on `v3.0.0`. Use RSL-RL train path above as the Lab loop skeleton; RSSM + BEV heads are PhysiBot Part 2 code (later pass). |

Details: [`docs/adaptation-notes/isaac-lab.md`](docs/adaptation-notes/isaac-lab.md), [`docs/adaptation-notes/learned-navigation.md`](docs/adaptation-notes/learned-navigation.md).

### Shared with Part 1 vs replaced

| Shared (keep) | Replaced in Part 2 track |
|---------------|---------------------------|
| Ch. 01–06 physical-models foundation | Ch. 07 AMCL → P2-04 latent state |
| Docker / Humble / Isaac Lab `v3.0.0` pins | Ch. 08 SLAM/occupancy → P2-03 **BEV occupancy logits** (**first-class lab**) |
| URDF / frames / Limo hardware story | Ch. 09 Nav2 → P2-05 **MPPI-in-latent** rollout |
| Safety, DDS, Spark booking principles | Ch. 10–14 roles → P2-02/06/07/08/09 (Isaac earlier; Orin fine-tune; WM capstone) |

Skip map detail: [`chapters/part2/00-outline.md`](chapters/part2/00-outline.md) § Part 1 → Part 2 skip map.

### On-robot compute (stock Orin Nano)

| Item | Decision |
|------|----------|
| Assumed hardware | **AgileX Limo Pro + default Jetson Orin Nano** shipped with the robot |
| DreamerV3-class pretrain | **DGX Spark / Lab GPUs** — not Orin |
| On-robot fine-tune | Feasible on **stock Orin Nano** with locked Q5 scope (RSSM head only, planner frozen, ≤30 min) |
| Mandatory newer Orin (NX / etc.)? | **No** — not required for course labs |
| Optional upgrade reference | Orin Nano “Super” modes ≈ JetPack/power-mode software on the same module; Orin NX module swap only as optional lab-ops after AgileX/lab confirmation — see [`docs/adaptation-notes/limo.md`](docs/adaptation-notes/limo.md) |

### Remaining STATUS open items

None for the Part 2 teaching-stack questionnaire (Q1–Q8 locked). Still open for later implementation / ops (not inventable here): JetPack/image pins on LMS; fleet tire radius measurement; stub laser license swap.

### Non-goals still in force

- No production policy weights or full training pipelines in this pass.
- Do **not** delete Nav2 content from the classical tree / `main` intent.
- Do **not** rewrite Part 1 as if Nav2 were gone globally.
- Do **not** silently assume Orin NX / Super / other modules beyond the stock Limo Orin Nano.

---

## Review checklist (classical track — already resolved on main)

### Narrative (`chapters/`, `textbook/`)

- [x] Full-course prose drafted (Ch. 01–14 + outline) — from PR #2 sources on this branch
- [x] Pedagogical defaults resolved (Docker/WSL2, frames, launches, Gazebo vs Isaac, Nav2 DWB, safety, Spark queue, capstone) — see **Narrative defaults** below
- [x] Figures / diagrams added (`textbook/figures/`: TF tree, Bayes recursion, Nav2 BT sketch)
- [x] Capstone rubric weights + **sample calendar** (placeholder term dates clearly marked in Ch. 14)

### Labs & code (`labs/`, `code/ros2_ws/`, `docker/`)

- [x] Progressive labs ladder (`labs/01` … `09` + Isaac/Orin documentation-first labs)
- [x] Packages: `physibot_description`, `physibot_sim`, `physibot_bringup`
- [x] Freeze upstream `limo_ros2` humble SHA (`dcc5a8637f83236ed6778af86ad826e46a20cd92`) in `docs/adaptation-notes/limo.md`
- [ ] Swap stub laser / meshes after license review (still open)
- [x] Docker Compose smoke **documented** (host CI green without Docker; optional job commented in `.github/workflows/smoke.yml` — enable when runners can pull `ros:humble`)
- [x] Align chapter + lab launch names with real files (`description`, `sim_diff_drive`, `localization`, `mapping`, `nav2`)
- [x] `nav2_params.yaml` comments diffed vs Nav2 Humble + AgileX open_class (no vendored trees); teaching controller **DWB**
- [x] `labs/10-isaac-lab/` and `labs/12-orin-deploy/` documentation-first procedures (Spark vs Orin roles)

### Hardware numbers (published AgileX Limo Pro + labeled estimates)

Sources: [Limo Pro user manual tech specs](https://github.com/agilexrobotics/limo_pro_doc/blob/master/Limo%20Pro%20user%20manual(EN).md), [LIMO ROS2 Humble doc](https://github.com/agilexrobotics/limo_ros2_doc/blob/master/LIMO-ROS2-humble(EN).md).

| Quantity | Course value | Where defined | Status |
|----------|--------------|---------------|--------|
| Body L×W | **0.322 × 0.220 m** | `limo_body.xacro`, Nav2 comments | Published overall footprint |
| Overall height | **0.251 m** | docs / `overall_height` xacro property | Published; URDF visual box stays 0.180 m hull |
| Wheelbase | **0.200 m** | `limo_body.xacro` | Published |
| Tread (track width) | **0.175 m** | URDF, `kinematics.py`, odom | Published |
| Wheel radius | **0.040 m** | URDF, kinematics, odom | **Teaching estimate only** — not in AgileX body table; measure tire |
| \(v_{\max}\) | **1.0 m/s** | odom + Nav2 comments | Published no-load max |
| Frames | `base_footprint` → `base_link` → `laser_link` / `camera_link` / `imu_link` | URDF + Ch. 02–03 | Locked to course URDF |

Unit test `tests/unit/test_hardware_constants.py` fails if URDF / sim defaults drift.

### PDF / DOCX export

| Artifact | Status | Path / command |
|----------|--------|----------------|
| **DOCX** | Verified (Pandoc) | `./docs/export-tools/export-stub.sh` → `textbook/exports/physibot.docx` (gitignored) |
| **PDF** | **Verified** (Pandoc + XeLaTeX + DejaVu; post–PR #4/#5 refresh) | Sample: [`textbook/exports/physibot.pdf`](textbook/exports/physibot.pdf) (~295 KB, 46 pp, CC BY-NC 4.0) |
| Quarto | Preferred when installed; not required for sample | `quarto render textbook/physibot.qmd --to pdf --output-dir textbook/exports` |
| **Docker PDF** (no host TeX) | Recipe committed | `./docs/export-tools/export-pdf-docker.sh` → builds `docker/Dockerfile.textbook` |

Host packages: `pandoc`, `texlive-xetex`, `texlive-fonts-recommended`, `texlive-latex-extra`, `fonts-dejavu`.  
Export uses `markdown+tex_math_single_backslash` so `\(...\)` math survives XeLaTeX.

### Tests (student-runnable on host)

```bash
bash tests/smoke/test_repo_layout.sh
python3 -m pytest tests/unit tests/integration -q
```

| Suite | Covers |
|-------|--------|
| `tests/smoke/` | Layout, Humble pin, lab ladder, launch paths |
| `tests/unit/test_diff_drive_kinematics.py` | Unicycle + wheel Jacobian edge cases |
| `tests/unit/test_hardware_constants.py` | URDF ↔ sim ↔ Nav2 number consistency |
| `tests/integration/test_launch_and_packages.py` | Launch AST parse, package.xml, setup scripts |
| `tests/integration/test_export_sources.py` | Chapters ↔ Quarto ↔ export script wiring |

CI: `.github/workflows/smoke.yml` (layout + pytest unit/integration) — **required green path**.  

**Docker Compose smoke** (needs Docker daemon + `ros:humble` pull; not available on all cloud agents):

```bash
docker compose -f docker/compose.yaml build ros2
docker compose -f docker/compose.yaml --profile smoke run --rm smoke
```

Optional `ros2-image` job remains commented in the workflow until runners reliably pull Humble.

---

## Narrative defaults (resolved without waiting on professor)

Chapter footers now say **Pedagogical defaults (resolved)** instead of open edit notes.

| # | Topic | Resolution |
|---|-------|------------|
| 1 | Docker host matrix | Linux required; WSL2 supported with caveats (Ch. 01 §1.6) |
| 2 | Frame / URDF names | Locked to `physibot_limo` / `limo_body` (`base_footprint`…) |
| 3 | Limo Pro parameters | Published L×W×H / wheelbase / tread / \(v_{\max}\); wheel radius labeled estimate |
| 4 | Launch names | `description`, `sim_diff_drive`, `localization`, `mapping`, `nav2` (+ `sim_stub`) |
| 5 | Gazebo vs Isaac | Stub sim (+ Gazebo when licensed) for Ch. 03–09; Isaac Lab from Ch. 10 |
| 6 | Topics + bags | Stub topic graph in Ch. 05; bags outside git |
| 7 | Nav2 defaults | **DWB** teaching default; MPPI optional; Compose profile `nav2` |
| 8 | Isaac Lab pin | **`v3.0.0`** + Humble `ros2` profile (Ch. 10 / Part 2; Spark+ROS rationale in Part 2 Q4) |
| 9 | Safety / networking | E-stop + `ROS_DOMAIN_ID` principles in Ch. 11–12; secrets on LMS |
| 10 | Spark booking | Generic lab-queue guidance (Ch. 13); URLs on LMS |
| 11 | Capstone | Default rubric weights; physical optional; **sample calendar** marked |
| 12 | Figures | `textbook/figures/{tf-tree,bayes-recursion,nav2-bt-sketch}.svg` |

**Still open (true blockers / lab-local):** fleet tire measurement for wheel radius; LMS secrets (SSID, domain IDs, Spark booking URL); JetPack / Orin image pins (may stay LMS-local).

## What to edit — labs / code

1. ~~Freeze `limo_ros2` **humble** SHA in `docs/adaptation-notes/limo.md`.~~ Done: `dcc5a8637f83236ed6778af86ad826e46a20cd92`.
2. Replace stub laser with Gazebo/Isaac sensor once assets are licensed.
3. ~~Diff `nav2_params.yaml` against AgileX Nav2 examples after SHA freeze.~~ Done (comments + `nav2.md` table; teaching controller **DWB**; no vendored trees).
4. ~~Fill `labs/10-isaac-lab/` and `labs/12-orin-deploy/` when pins exist.~~ Done (documentation-first; Isaac not in CI).
5. Keep secrets (hostnames, Wi-Fi, keys) out of git.
6. Enable optional Compose smoke CI job when runners can pull `ros:humble`.

---

## ROS 2 / Isaac Lab decision

| Field | Value |
|-------|-------|
| **Pinned ROS 2 distro** | **Humble** |
| **Isaac Lab release** | **`v3.0.0`** (GA) — kept after Spark+ROS review (Part 2 Q4) |
| **Rationale** | Best joint fit: official Spark playbook targets Lab **3.0** + Sim 6.2; Lab `ros2` Docker profile installs Humble; one distro for Compose + Lab. |
| **Isaac Lab profile** | `ros2` (`Dockerfile.ros2`, `.env.ros2`) |
| **Spark ops revision** | NVIDIA playbook commit **`4b081ff69eee56bb65137b762f2d265eb92ec36e`** on `release/3.0.0` when building on Spark (re-verify each term) |
| **Caveat** | Re-verify each term — Lab ROS2 images have broken during Python upgrades before; Spark feature matrix has known limitations (SkillGen, XR, livestream, etc.). |

### Evidence links

1. [Isaac Lab `v3.0.0` installation](https://isaac-sim.github.io/IsaacLab/v3.0.0/source/isaaclab/installation.html) — `ros2` profile = base + Humble; aarch64 / DGX Spark.
2. [Isaac Lab `v3.0.0` GitHub release](https://github.com/isaac-sim/IsaacLab/releases/tag/v3.0.0).
3. [NVIDIA Isaac Lab installation hub](https://docs.nvidia.com/isaaclab/isaac-lab/installation).
4. [Set Up Isaac Sim and Isaac Lab \| DGX Spark](https://build.nvidia.com/spark/isaac) — Lab 3.0 + Sim 6.2; sample task `Isaac-Velocity-Rough-H1`.
5. [Isaac Sim ROS 2 tutorials](https://docs.isaacsim.omniverse.nvidia.com/latest/ros2_tutorials/index.html) — Humble and Jazzy.
6. [Isaac Sim differential drive (Jetbot)](https://docs.isaacsim.omniverse.nvidia.com/latest/controllers/tutorial_differential_drive.html).

### Upstream pins

| Component | Pin |
|-----------|-----|
| NVIDIA Isaac Lab | Git tag **`v3.0.0`** (+ Spark ops commit above when following NVIDIA Spark playbook) |
| AgileX `limo_ros2` | https://github.com/agilexrobotics/limo_ros2 branch **`humble`** @ **`dcc5a8637f83236ed6778af86ad826e46a20cd92`** |
| AgileX Nav2 example (diff only) | `agilex_open_class` `limo/limo_bringup/param/nav2.yaml` @ `8e799754af623c3cec954b74b186d63d6ce8fa62` |
| Nav2 / slam_toolbox | Humble apt (`INSTALL_NAV2=1` Compose profile); controller **DWB** |

---

## Known gaps (not blocking professor narrative review)

- No Docker daemon on some cloud agents → document Compose smoke locally; host pytest/layout CI is the required path.
- Isaac Lab + Orin labs are documentation-first (not full Isaac/Orin CI).
- Stub laser / vendor meshes still pending license review.
- Sample PDF has minor Unicode fallbacks for rare box-drawing glyphs in code fences (content intact).
- Full Quarto PDF theme / print CSS not customized yet (Pandoc book geometry is the verified path).

## How to regenerate exports

```bash
# Host (pandoc + TeX)
./docs/export-tools/export-stub.sh

# Docker (no host TeX)
./docs/export-tools/export-pdf-docker.sh

# Quarto
mkdir -p textbook/exports
quarto render textbook/physibot.qmd --to pdf --output-dir textbook/exports
quarto render textbook/physibot.qmd --to docx --output-dir textbook/exports
```

Details: [`docs/export-tools/README.md`](docs/export-tools/README.md).
