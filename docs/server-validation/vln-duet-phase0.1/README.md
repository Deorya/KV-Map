# VLN-DUET Phase 0.1 Environment Alignment

## Goal

Phase 0.1 focused on environment and resource alignment for VLN-DUET R2R eval on the server. No training was started, no KV-map code was written, and VLN-DUET source code was not modified.

Baseline repo:

- Path: `/mnt/disk/deorya/workspace/KV_Map/baselines/VLN-DUET`
- Commit: `93e8b233164bc079a6db48b8a0a78d123ec8de41`
- Branch: `main`

## Summary

Current result: R2R eval still cannot start end-to-end, but the blocker set is narrower.

Progress in this round:

- Created isolated Python env at `/mnt/disk/deorya/workspace/KV_Map/.conda-envs/vlnduet`.
- Installed Python 3.8.5, VLN-DUET Python dependencies, `line_profiler`, and CPU `torch==1.7.1+cpu`.
- Fixed `tensorboardX==2.4.1` import by pinning `protobuf==3.20.3`.
- Confirmed all Python dependencies import except `MatterSim`.
- Added local symlink data layout under `baselines/VLN-DUET/datasets/R2R` without copying large files.
- Confirmed ScaleVLN CLIP feature HDF5 keys match VLN-DUET `scan_viewpoint` lookup.
- Confirmed ScaleVLN finetune checkpoints have VLN-DUET-compatible top-level keys: `vln_bert` and `critic`.
- Confirmed ViT-B/16 checkpoint expects 512-d image features; ViT-H/14 checkpoint expects 1024-d image features.

Remaining blockers:

- `nvidia-smi` cannot communicate with the NVIDIA driver, and `.cuda()` is not runnable.
- `MatterSim` is not installed and no `MatterSim*.so` was found.
- `bert-base-uncased` is not available in local HuggingFace cache.
- Stock VLN-DUET parser only maps `features=vitbase`; CLIP features require either a symlink alias plus `--image_feat_size 512/1024`, or a small parser mapping change.

Smoke test status: skipped. Preconditions were not satisfied because `MatterSim` import fails and `.cuda()` cannot run.
