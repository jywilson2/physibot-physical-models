# Lab P2-04 — Limo on-robot fine-tuning (sketch)

**Chapters:** Part 2 · 06–07 (Spark scale in P2-08 as needed)  
**Hardware:** sim gate first; then **AgileX Limo Pro + stock Jetson Orin Nano** (module shipped with the robot)  
**Status:** outline — fine-tune defaults **locked**; no hard GPU-time caps

## Goal

Deploy a sim-validated world-model / planner stack to the **stock** Orin Nano and
run a **supervised on-robot fine-tune** under lab safety rules. Heavy pretrain
uses DGX Sparks; Orin focuses on inference + light **RSSM-head** updates.
**Do not assume Orin NX / Super hardware** — stock Nano is the course target and
is sufficient for these defaults (upgrade optional reference only; see
[`docs/adaptation-notes/limo.md`](../../../docs/adaptation-notes/limo.md)).

## Locked fine-tune defaults (2026-11-28)

| Knob | Default |
|------|---------|
| On-robot compute | **Stock Limo Orin Nano only** |
| Updated modules | **Dynamics / RSSM head only** |
| Encoder | Frozen unless the lab documents a measured sim→real gap (then light adapt only) |
| MPPI-in-latent planner | **Frozen** |
| Max supervised session | **30 minutes** (ops / battery / safety — not a GPU pedagogy cap) |

## Prefer adapting

- Classical [`labs/12-orin-deploy/`](../../12-orin-deploy/) image / networking checklists
- AgileX `limo_ros2` humble pin ([adaptation notes](../../../docs/adaptation-notes/limo.md))
- Course artifact sync from Spark jobs (Part 2 Ch. 08)

## Student path (sketch)

1. Pass P2-06 go / no-go checklist (sim metrics + e-stop drill).
2. Bring up sensors + teleop on Orin; verify TF / DDS / `ROS_DOMAIN_ID`.
3. Run frozen inference to a short goal; log interventions.
4. Collect fine-tune data; update **RSSM / dynamics head only**; keep planner frozen; stop by **30 minutes**.
5. Rollback plan tested once.

## Acceptance (sketch)

- [ ] Before/after metrics table.
- [ ] Evidence that planner stayed frozen and session ≤ 30 minutes.
- [ ] Safety abort demonstrated (or dry-run documented if hardware unavailable).
- [ ] No claim of unlimited hallway autonomy — fine-tune is supervised.

## Open (ops / LMS)

- Exact JetPack / image pins for the term (may stay LMS-local).
