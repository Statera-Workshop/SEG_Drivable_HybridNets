# SEG_Drivable_HybridNets

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.segmentation` |
| Learning paradigm (method) | supervised (original training; inference only here) |
| weights_origin | public |
| evidence_level | not_applicable (inference only, not a TrainingRun) |
| S verdict | **pass** (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 5).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | public pretrained weights, inference only |
| Data | KITTI-STEP validation sequences (every 10th frame) |
| Verdict | **pass** - above the reference, repeatable |
| Metric | drivable area IoU with road = **0.6154** (reference: chance / trivial baseline = 0.4168) |
| Compute | 0.003 GPU-h on one RTX 4090, seed 777 |


## Notes

HybridNets (Vu et al. 2022), official repository and hybridnets.pth (MIT), road head only, 640 px; 250 frames; precision 0.943, recall 0.639; repeat agreement 1.00000; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/scene_infer.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/scene_infer.py --model hybridnets
python - <<'EOF'
import json; print(json.load(open("runs/scene_hybridnets/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
