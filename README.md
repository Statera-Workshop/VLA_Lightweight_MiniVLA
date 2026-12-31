# VLA_Lightweight_MiniVLA

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `control.action_policy` |
| Learning paradigm (method) | multi-stage (original training; inference only here) |
| weights_origin | public |
| evidence_level | not_applicable (inference only, not a TrainingRun) |
| S verdict | **pass** (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | public pretrained weights, inference only |
| Data | synthetic table-top scenes (5) with a pick-up instruction |
| Verdict | **pass** - finite, repeatable, input-dependent |
| Metric | inference checks passed (finite, repeatable, input-dependent) = **3.0** (reference: chance / trivial baseline = 3.0) |
| Compute | 0.298 GPU-h on one RTX 4090, seed 777 |


## Notes

MiniVLA (Belkhale & Sadigh 2024), Qwen2.5 0.5B Prismatic, LIBERO-90; weights Stanford-ILIAD/minivla-libero90-prismatic; code https://github.com/Stanford-ILIAD/openvla-mini; action shape (7,), first action [-0.0007, 0.4856, -0.1814, 0.0005, 0.0002, -0.0003, 0.0]; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/vlainfer.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/vlainfer.py --model minivla
python - <<'EOF'
import json; print(json.load(open("runs/vla_minivla/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
