# RTAB-Map SLAM Onboard COBRA — A Snake-Inspired Rolling Robot

> Real-time appearance-based SLAM deployed onboard a snake-inspired robot. Stack: **Intel RealSense D435i** (RGB-D + IMU) feeding a **Jetson Orin NX 8GB**, benchmarked against **OptiTrack** ground truth.

**Course:** EECE 5554 — Robotic Sensing & Navigation (Fall 2024, Northeastern University)
**Authors:** Group 12 — Henry Noyes · Nishad Rajhans · Sai Kiran Athaluri · Mayank Goud Polagoni

---

## What this project did

The COBRA platform is a **snake-inspired rolling robot** developed at Northeastern. Mapping with COBRA is hard because:

- It moves with sidewinding gaits, producing irregular base-link motion
- The body articulates 11 joints, giving the camera a **non-standard motion profile** unlike a wheeled robot
- Onboard compute is constrained — a Jetson Orin NX 8GB

We deployed **RTAB-Map (Real-Time Appearance-Based Mapping)** onboard the platform, using only the RealSense D435i's RGB-D + IMU streams. We benchmarked the resulting odometry against an **OptiTrack motion capture system** ground truth using **Evo**.

### Key findings

- **Slow gaits work well.** RTAB-Map produces clean trajectories and dense colored point clouds when COBRA moves slowly and continuously.
- **Fast sidewinding breaks visual SLAM.** Loop closure rates drop sharply when COBRA's body moves faster than the visual feature tracker can keep up — motion blur and rapid viewpoint changes cause feature dropouts.
- **Sparse-feature scenes are even worse.** Smooth or repetitive surfaces (open garage floors, single-color walls) starve the SIFT/Bag-of-Words feature extractor.
- **Proposed remedies in the report:** LiDAR fusion to recover from visual feature dropouts, and IMU-tighter coupling to dead-reckon through SLAM dropouts.

---

## Repository contents

This is a **documentation-only repository** because:

- **No source code** — RTAB-Map is open-source and the deployment was configuration + on-platform tuning, not new algorithm development
- **Dataset videos are 419 MB total** — they exceed GitHub's 100 MB-per-file limit on free accounts

```
cobra-rtab-slam/
└── report/
    └── Final_Presentation.pdf      # Full methodology, results, OptiTrack benchmarks
```

### Where the videos are

The recorded RTAB mapping sessions and dataset recordings — including:

- `RSN RTAB MAPPING DATASET.mp4` (66 MB)
- `RTAB MAPPING DATASET.mp4` (98 MB)
- `results.mp4` (64 MB) — final mapping run
- `fast-sidewind.mp4` (65 MB) — failure mode demo
- `garage.mp4` (64 MB) — sparse-feature failure case
- `boxes.mp4` (35 MB)
- `open.mov` (5 MB)

…are available on request. Email me to receive a link.

---

## Hardware

| Component | Spec |
|---|---|
| Robot | COBRA — 11-joint snake-inspired rolling robot (Northeastern) |
| Camera | Intel RealSense D435i (RGB-D + IMU) |
| Onboard compute | NVIDIA Jetson Orin NX 8GB |
| Software | ROS 2 + RTAB-Map |
| Ground truth | OptiTrack motion capture |
| Evaluation | Evo (trajectory error metrics) |

---

## Methodology

```
        ┌──────────────────────────────────────────┐
        │  COBRA Robot  (sidewinding gait)         │
        │  + RealSense D435i camera                │
        │  + Jetson Orin NX 8GB                    │
        └──────────────────┬───────────────────────┘
                           │
                ┌──────────┴──────────┐
                │ RGB-D stream + IMU  │
                ▼                     ▼
        ┌──────────────────┐    ┌──────────────────┐
        │   RTAB-Map       │    │   OptiTrack      │
        │   (onboard)      │    │   (ground truth) │
        └────────┬─────────┘    └────────┬─────────┘
                 │ trajectory             │ trajectory
                 └────────┬───────────────┘
                          ▼
                ┌──────────────────────┐
                │       Evo            │
                │  (RPE, ATE, scale)   │
                └──────────────────────┘
```

---

## Results summary

See `report/Final_Presentation.pdf` for:

- Quantitative trajectory error vs. OptiTrack (RPE, ATE)
- Scale recovery analysis
- Loop closure success rates by gait type
- Failure mode analysis (fast sidewinding, sparse features)
- Proposed extensions: LiDAR fusion, tighter IMU coupling

---

## References

- Labbé & Michaud (2019). *RTAB-Map as an open-source lidar and visual simultaneous localization and mapping library for large-scale and long-term online operation.*
- Grupp (2017). *Evo — Python package for the evaluation of odometry and SLAM.*

---

## Authors

**Group 12 — Northeastern EECE 5554 (Fall 2024)**

- **Mayank Goud Polagoni** · M.S. Robotics · [mayankpolagoni.space](https://mayankpolagoni.space)
- Henry Noyes
- Nishad Rajhans
- Sai Kiran Athaluri

Contact: polagoni.m@northeastern.edu
