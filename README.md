# Semantic-Instance Color Lifting for Label-Free 3D Object Detection: Verification Artifacts

Companion evidence repository for the manuscript:

> **Semantic-Instance Color Lifting for Label-Free 3D Object Detection: Joint Geometric Repair and Self-Calibrating Size Priors**
> Xiang Lu, YongXing Jia*, and Zhanke Yu
> College of Communications Engineering, Army Engineering University of PLA, Nanjing, China

## Release Status (Peer-Review Artifact Stage)

This repository currently provides **complete, auditable verification artifacts** supporting every quantitative table, confidence interval, baseline audit, and vector figure in the manuscript during peer review. Full pipeline source code, Unity scene generators, and end-to-end benchmark runners will be released in this repository upon manuscript acceptance.

## Repository Contents

| Path | Description | Manuscript Link |
|---|---|---|
| `fgr_audit/PATCHES.md` | Exact line-level documentation of the two undocumented ground-truth dependencies removed from the public FGR codebase for fair same-input evaluation. | Section V-B, Table II |
| `metrics/kitti_ablation_ap.csv` | Complete KITTI *val* cumulative ablation results (Easy / Moderate / Hard $\mathrm{AP}_{R40}$ across Car, Pedestrian, Cyclist). | Table I |
| `metrics/kitti_oracle_ap.csv` | Single-factor oracle error decomposition vs. joint training-free geometric repairs on KITTI *val*. | Fig. 4, Section V-A |
| `metrics/kitti_recall_distance.csv` | Range-binned Car 3D recall (0--70 m) across pipeline stages and the rejected uniform coordinate-compression control. | Fig. 3, Section V-A |
| `metrics/kitti_reg_errors.csv` | Per-instance yaw error ($|\Delta\theta|$, mod $180^\circ$) and BEV center error ($\|\Delta\mathbf{c}_{xy}\|_2$) before and after shape-constrained planar registration. | Fig. 5, Section V-A |
| `metrics/av2_bootstrap_cis.json` | 2000-resample log-level cluster bootstrap confidence intervals and paired log-level differences across all 10 held-out Argoverse 2 validation logs (IoU 0.7 and 0.5). | Table III, Section V-C |
| `metrics/unity_openset_coco.csv` | Per-class 2D and 3D (BEV IoU 0.1 / 0.2 / 0.5) recall on the Unity aerial test half (300 frames, trajectory-integrated scans) using off-the-shelf COCO weights. | Table IV, Fig. 6 |
| `metrics/unity_openset_finetuned.csv` | Per-class 2D and 3D recall using the 2D fine-tuned front end with the 3D lifting stage unchanged. | Table IV, Fig. 6 |
| `metrics/unity_bootstrap_cis_*.json` | 30-frame time-block bootstrap 95% confidence intervals for all nine Unity aerial categories (COCO and fine-tuned front ends). | Section V-D |
| `metrics/rtx5070ti_timing_and_extrinsic_probe.json` | Measured per-stage latency breakdown (200 strided KITTI *val* frames, RTX 5070 Ti 12 GB, 1280 px) and extrinsic calibration perturbation sensitivity (500 strided frames across $0^\circ$--$2^\circ$ rotation and 0--10 cm translation error). | Section IV-B, V-B |
| `figures/*.pdf` | High-resolution vector PDF copies of the manuscript architecture diagram and quantitative charts. | Figs. 1, 3--6 |

## Key Headline Results Verified in `metrics/`

- **KITTI *val* (3769 frames, moderate $\mathrm{AP}_{R40}$)**: Car 3D@0.7 rises from `0.14%` to `19.45%`; Pedestrian 3D@0.5 rises from `0.54%` to `24.19%`; Cyclist 3D@0.5 rises from `0.00%` to `11.16%`.
- **Argoverse 2 (10 held-out logs, 0--30 m, Car 3D@0.7)**: Label-free multi-mode self-calibration reaches `29.18%` (pooled) vs. `8.29%` (KITTI label statistics) and `7.95%` (AV2 ground-truth mean oracle); plugging self-calibrated bounds into FGR stage II raises FGR from `19.06%` to `20.52%` (paired log-level diff `+2.4 [+0.4, +5.1]`).
- **Unity Aerial Open-Set (300 test frames, 30 m survey leg)**: Fine-tuning only the 2D front end raises Helicopter 3D recall at BEV IoU 0.5 from `0.18 [0.07, 0.27]` to `0.60 [0.54, 0.67]` with the 3D stage unchanged.
- **Runtime & Extrinsic Sensitivity (RTX 5070 Ti, 1280 px)**: Mean `68.7 ms` (200-frame stage profile) / `70.2--71.8 ms` (full 3769-frame runs, ~14 Hz); under $0.5^\circ$/3 cm extrinsic perturbation, Car 3D@0.5 retains `96.9%` of clean AP (`38.00% -> 36.83%`).

## Post-Acceptance Full Release Plan

Upon final acceptance, the following components will be pushed to this repository under permissive open-source licenses:
1. Full four-stage semantic-instance color lifting and joint geometric repair source code (`color_lifting/`).
2. Label-free multi-mode quantile self-calibration and KITTI/AV2/Unity evaluation harnesses.
3. Reproducible Unity aerial benchmark generation scripts and CC0 asset manifests.
4. Byte-range KITTI archive integrity audit and devkit patch scripts.
