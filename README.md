# LIDAR_Seg_Cylinder3D

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.segmentation` |
| Learning paradigm (method) | supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 1/1 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI object LiDAR scans, 4 classes from the 3D boxes |
| Verdict | **pass** - converged, above the reference: position prior (labels of another scan) |
| Metric | val point mIoU (4 classes) = **0.5975** (reference: chance / trivial baseline = 0.2447) |
| Training loss, first 10 % → last 10 % | 0.37868 → 0.08209 |
| Compute | 0.275 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 1/1 pass |

![training loss](results/curve.png)

## Notes

Cylinder3D (Zhu et al. 2021): cylindrical partition, asymmetrical residual blocks (1x3x3 + 3x1x3 kernels), dimension-decomposed context and a point-wise refinement. Workshop: dense 128 x 128 x 16 cylinder grid; class IoU [0.972, 0.598, 0.453, 0.366], reference [0.922, 0.052, 0.0, 0.005]; 8000 steps, batch 8; peak VRAM 6.5 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/scene4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/scene4.py --model cylinder3d
python - <<'EOF'
import json; print(json.load(open("runs/scn4_cylinder3d/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
