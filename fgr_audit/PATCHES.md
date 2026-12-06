# Audit Patches for FGR Geometric Baseline (`weiyithu/FGR`)

Baseline reference: Y. Wei, S. Su, J. Lu, and J. Zhou, "FGR: Frustum-Aware Geometric Reasoning for Weakly Supervised 3D Vehicle Detection," *Proc. IEEE Int. Conf. Robot. Autom. (ICRA)*, pp. 4348--4354, 2021. Public repository (`weiyithu/FGR`, `main` branch, MIT License, fetched 2026-12-03).

To ensure a fair, label-independent same-input comparison given identical YOLO26-seg 2D bounding boxes, the following minimal patches were applied to the released FGR stage-I/II code:

1. **Remove 3D Ground-Truth Point-Count Filtering (`save_region_grow_result.py`)**:
   The released evaluation script discards candidate objects containing fewer than 30 LiDAR points inside the *ground-truth 3D bounding box*. Our patched baseline disables this ground-truth check by default and instead requires at least 30 segmented cluster points (`FGR_GT_FILTER=1` restores original behavior).

2. **Use 2D Detector Boxes Instead of Projected 3D Ground-Truth Boxes for Frustum Construction (`utils/kitti_utils_official.py`, `read_obj_data`)**:
   In the released code, the frustum rectangle `boxes[0]` is formed by projecting the *ground-truth 3D box* onto the image plane rather than using the 2D box columns (`boxes_origin`, which are only used for truncation checks). Setting `FGR_BOX_SOURCE=label2d` builds frustums directly from the supplied 2D detector boxes.

3. **Propagate 2D Confidence Scores for Official Devkit Ranking**:
   The unpatched script omits detection scores when writing output label files. Column 16 (2D detector confidence) is read from the input and written to the output so that the official KITTI $\mathrm{AP}_{R40}$ evaluator ranks detections properly.

4. **Remaining Known Orientation Detail (`detect.py`)**:
   The released stage-II code resolves $180^\circ$ heading ambiguity using the input file's `rotation_y` field. With 2D-only inputs (`rotation_y = 0`), this affects orientation-aware AOS only and has zero effect on KITTI 2D, BEV, or 3D AP.

5. **Minor Runtime Compatibility Fixes**:
   Replaced `easydict` with a lightweight dictionary wrapper and cast OpenCV drawing coordinates to `int` in `utils/visual.py` for OpenCV $\ge 4.5$ compatibility.
