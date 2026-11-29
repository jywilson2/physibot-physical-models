# Bibliography

> **License:** Teaching notes under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).  
> **Scope:** Short relevance blurbs and outbound links only — do **not** paste copyrighted paper text into coursework.  
> **How linking works:** In-chapter footnotes (`[^fn-…]`) expand to a one-line note that links here via `#bib-…` anchors. Each entry below has a **direct URL** (PDF/HTML, docs page, and/or code repo). Prefer the code / Papers-with-Code-style hubs when learning algorithms.

In Pandoc and Quarto book builds, footnotes are collected automatically; bibliography anchors resolve within the same rendered document.

---

### [1] ROS 2 Humble documentation {#bib-ros2-humble}

**Source.** Open Robotics. *ROS 2 Humble Hawksbill documentation.*  
**URL:** <https://docs.ros.org/en/humble/>

**Why cited.** Pins the student distro used throughout PhysiBot containers and launch files; chapters send readers here for core ROS 2 APIs rather than reinventing tutorials inside the narrative.

---

### [2] Navigation2 documentation {#bib-nav2-docs}

**Source.** Nav2 project. *Navigation2 documentation* (rolling site; course still targets Humble packages).  
**URL:** <https://docs.nav2.org/rolling/>  
**Code:** <https://github.com/ros-navigation/navigation2>

**Why cited.** Canonical architecture reference for planners, controllers, costmaps, and behavior trees that Part 1 adapts for the Limo-class footprint instead of writing a custom navigator.

---

### [3] Nav2 DWB controller configuration {#bib-nav2-dwb}

**Source.** Nav2 project. *DWB controller configuration guide.*  
**URL:** <https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/controller_plugins/dwb_controller/>

**Why cited.** Documents the trajectory-scoring local controller that is PhysiBot’s **teaching default** in `nav2_params.yaml` (critics, kinematics limits, footprint interaction).

---

### [4] Nav2 MPPI controller configuration {#bib-nav2-mppi}

**Source.** Nav2 project. *MPPI (MPPIC) controller configuration.*  
**URL:** <https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/controller_plugins/mppi_controller/configuring_mppic/>

**Why cited.** Defines the sampling / cost vocabulary students reuse when Part 2 replaces Nav2 runtime with **MPPI-in-latent**, keeping terminology continuous across tracks.

---

### [5] Nav2 AMCL configuration {#bib-nav2-amcl}

**Source.** Nav2 project. *Configuring AMCL.*  
**URL:** <https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/others/configuring_amcl/>

**Why cited.** Practical parameter surface for Adaptive Monte Carlo Localization on a known map — the classical Ch. 07 bringup target paired with course `localization.launch.py`.

---

### [6] Monte Carlo Localization (Fox et al., 1999) {#bib-mcl-fox1999}

**Source.** Fox, D., Burgard, W., Dellaert, F., & Thrun, S. (1999). Monte Carlo Localization: Efficient Position Estimation for Mobile Robots. *AAAI.*  
**PDF:** <https://www.cs.cmu.edu/~thrun/papers/fox.aaai99.pdf>

**Why cited.** Introduces sample-based pose estimation with adaptive computational effort — the algorithm family behind Nav2 AMCL’s particle filter intuition in Chapter 07.

---

### [7] Probabilistic Robotics (book site) {#bib-probabilistic-robotics}

**Source.** Thrun, S., Burgard, W., & Fox, D. (2005). *Probabilistic Robotics.* MIT Press. Companion site.  
**URL:** <https://robots.stanford.edu/probabilistic-robotics/>

**Why cited.** Conceptual spine for Bayes filters, EKF/UKF/particles, occupancy mapping, and SLAM vocabulary used in Chapters 06–08 (cite ideas; obtain the book separately — no text is reproduced here).

---

### [8] slam_toolbox {#bib-slam-toolbox}

**Source.** Macenski, S., et al. *slam_toolbox* — 2D pose-graph laser SLAM for ROS.  
**Code / docs:** <https://github.com/SteveMacenski/slam_toolbox>

**Why cited.** The pose-graph 2D mapping stack PhysiBot prefers with Nav2 (lifelong options, map save/load) rather than students writing their own graph optimizer in Chapter 08.

---

### [9] Information-theoretic MPPI (Williams et al., 2017) {#bib-mppi-williams2017}

**Source.** Williams, G., Wagener, N., Goldfain, B., Drews, P., Rehg, J. M., Boots, B., & Theodorou, E. A. (2017). Information Theoretic MPC for Model-Based Reinforcement Learning. *ICRA.*  
**PDF:** <https://arxiv.org/pdf/1707.02342>  
**Abs:** <https://arxiv.org/abs/1707.02342>  
**Reference code (community):** <https://github.com/ferreirafabio/mppi_pendulum>

**Why cited.** Foundational sampling-based MPC derivation that motivates both Nav2’s MPPI plugin and Part 2’s **MPPI-in-latent** planner (sample action sequences, weight by cost, execute receding-horizon first action).

---

### [10] AgileX limo_ros2 (Humble) {#bib-limo-ros2}

**Source.** AgileX Robotics. `limo_ros2` ROS 2 packages.  
**Code:** <https://github.com/agilexrobotics/limo_ros2>  
**Course pin:** branch `humble` @ `dcc5a8637f83236ed6778af86ad826e46a20cd92` (see `STATUS.md` / `docs/adaptation-notes/limo.md`).

**Why cited.** Upstream drivers / description baseline PhysiBot adapts for the Limo Pro; course overlays remaps and teaching launches rather than greenfield hardware support.

---

### [11] AgileX Limo Pro user manual {#bib-limo-pro-manual}

**Source.** AgileX Robotics. *Limo Pro user manual (EN)* — published dimensions and specs.  
**URL:** <https://github.com/agilexrobotics/limo_pro_doc/blob/master/Limo%20Pro%20user%20manual(EN).md>

**Why cited.** Authoritative footprint / wheelbase / \(v_{\max}\) numbers mirrored into URDF and Nav2 comments so kinematics labs stay consistent with the physical base.

---

### [12] Isaac Lab v3.0.0 installation {#bib-isaac-lab}

**Source.** NVIDIA. *Isaac Lab v3.0.0 installation* (includes `ros2` / Humble Docker profile and DGX Spark notes).  
**URL:** <https://isaac-sim.github.io/IsaacLab/v3.0.0/source/isaaclab/installation.html>  
**Hub:** <https://docs.nvidia.com/isaaclab/isaac-lab/installation>

**Why cited.** Locks the course Isaac Lab pin and documents why Humble aligns student Compose, Nav2, and Lab ROS 2 images.

---

### [13] Isaac Lab Docker deployment guide {#bib-isaac-lab-docker}

**Source.** NVIDIA. *Isaac Lab Docker guide* (v3.0.0).  
**URL:** <https://isaac-sim.github.io/IsaacLab/v3.0.0/source/deployment/docker.html>

**Why cited.** Official container workflow Chapters 10 / 13 and Part 2 training chapters follow (`container.py` / Compose profiles) instead of bespoke cluster installs.

---

### [14] Isaac Lab v3.0.0 GitHub release {#bib-isaac-lab-release}

**Source.** NVIDIA Isaac Lab. Release tag `v3.0.0`.  
**URL:** <https://github.com/isaac-sim/IsaacLab/releases/tag/v3.0.0>

**Why cited.** Immutable tag students and staff re-verify each term; pairs with Spark playbook commit guidance in `STATUS.md`.

---

### [15] DGX Spark Isaac Lab playbook {#bib-spark-isaac}

**Source.** NVIDIA. *Set Up Isaac Sim and Isaac Lab | DGX Spark.*  
**URL:** <https://build.nvidia.com/spark/isaac>

**Why cited.** Current Spark ops path (Lab 3.0 + Isaac Sim 6.2, sample tasks such as `Isaac-Velocity-Rough-H1`) used when Chapter 13 / P2-08 scale world-model or RL jobs on shared Sparks.

---

### [16] Domain randomization (Tobin et al., 2017) {#bib-domain-rand}

**Source.** Tobin, J., Fong, R., Ray, A., Schneider, J., Zaremba, W., & Abbeel, P. (2017). Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World. *IROS.*  
**PDF:** <https://arxiv.org/pdf/1703.06907>  
**Abs:** <https://arxiv.org/abs/1703.06907>

**Why cited.** Classic sim-to-real method of randomizing visual / dynamics parameters in simulation — the conceptual counterpart to system identification in Chapter 11 and Part 2 sim-to-real notes.

---

### [17] Dreamer (RSSM latent imagination) {#bib-dreamer-rssm}

**Source.** Hafner, D., Lillicrap, T., Ba, J., & Norouzi, M. (2020). Dream to Control: Learning Behaviors by Latent Imagination. *ICLR.*  
**PDF:** <https://arxiv.org/pdf/1912.01603>  
**HTML:** <https://arxiv.org/html/1912.01603>  
**HF Papers (PwC-style hub):** <https://huggingface.co/papers/1912.01603>  
**Reference code:** <https://github.com/google-research/dreamer>

**Why cited.** Introduces the recurrent state-space model (RSSM) and actor–critic learning in latent imagination that Part 2’s DreamerV3-class world-model story builds on.

---

### [18] DreamerV3 {#bib-dreamerv3}

**Source.** Hafner, D., Pasukonis, J., Ba, J., & Lillicrap, T. (2025). Mastering diverse control tasks through world models. *Nature* (arXiv:2301.04104).  
**PDF:** <https://arxiv.org/pdf/2301.04104>  
**HTML:** <https://arxiv.org/html/2301.04104>  
**Project page:** <https://danijar.com/project/dreamerv3/>  
**Nature (OA):** <https://www.nature.com/articles/s41586-025-08744-2>  
**Code:** <https://github.com/danijar/dreamerv3>  
**HF Papers (PwC-style hub):** <https://huggingface.co/papers/2301.04104>

**Why cited.** Primary reference for the course **DreamerV3-class RSSM** stack: categorical latents, robust losses, and imagination-based learning that P2-01 / P2-02 overlay onto Isaac Lab.

---

### [19] DreamerNav (indoor world-model navigation) {#bib-dreamernav}

**Source.** DreamerNav authors (2025). DreamerNav: learning-based autonomous navigation in dynamic indoor environments using world models. *Frontiers in Robotics and AI.*  
**HTML:** <https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2025.1655171/full>

**Why cited.** Pedagogical template for **depth + local occupancy → RSSM** indoor navigation (Isaac Sim training, hybrid planning) that PhysiBot Part 2 cites as the DreamerNav-style teaching path — even though the course still trains via a Lab overlay rather than vendoring their stack.

---

### [20] Lidar world-model navigation with DreamerV3 (code) {#bib-wm-lidar-nav}

**Source.** Steinmetz, R., et al. (2025). World Models for Autonomous Navigation of Terrestrial Robots from LIDAR Observations.  
**HTML:** <https://arxiv.org/html/2512.03429>  
**Code:** <https://github.com/raulsteinmetz/turtlebot-dreamerv3>

**Why cited.** Concrete open-source DreamerV3 + mobile-robot navigation pipeline (MLP-VAE over full lidar → latent dynamics) students can inspect when learning how RSSMs attach to wheeled platforms.

---

### [21] OccWorld (3D occupancy world model) {#bib-occworld}

**Source.** Zheng, W., Chen, W., Huang, Y., Zhang, B., Duan, Y., & Lu, J. (2024). OccWorld: Learning a 3D Occupancy World Model for Autonomous Driving. *ECCV.*  
**Abs:** <https://arxiv.org/abs/2311.16038>  
**PDF:** <https://arxiv.org/pdf/2311.16038>  
**Project:** <https://wzzheng.net/OccWorld/>  
**Code:** <https://github.com/wzzheng/OccWorld>

**Why cited.** OccWorld-style occupancy forecasting motivates Part 2’s **learned occupancy / BEV logits** lab: treat dense occupancy as a first-class scene representation that a world model can roll forward for planning.

---

### [22] Docker Compose documentation {#bib-docker-compose}

**Source.** Docker Inc. *Docker Compose overview.*  
**URL:** <https://docs.docker.com/compose/>

**Why cited.** Everyday student workflow for building/running the Humble image (`docker/compose.yaml`) introduced in Chapter 01.

---

### [23] colcon documentation {#bib-colcon}

**Source.** Open Robotics. *colcon — collective construction.*  
**URL:** <https://colcon.readthedocs.io/>

**Why cited.** Standard ROS 2 workspace build tool used in Lab 01 and every subsequent container exercise.

---

### [24] NVIDIA Jetson Orin product page {#bib-jetson-orin}

**Source.** NVIDIA. *Jetson Orin* embedded platform family (includes Orin Nano).  
**URL:** <https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-orin/>

**Why cited.** Hardware context for on-robot compute assumptions (stock Limo Orin Nano) in Chapters 12 / P2-07 — pair with AgileX image pins, not as a flashing tutorial substitute.

---

### [25] Creative Commons BY-NC 4.0 {#bib-cc-by-nc}

**Source.** Creative Commons. *Attribution-NonCommercial 4.0 International.*  
**URL:** <https://creativecommons.org/licenses/by-nc/4.0/>

**Why cited.** License under which PhysiBot textbook narrative chapters (including this bibliography’s teaching blurbs) are released; code remains Apache-2.0 separately.
