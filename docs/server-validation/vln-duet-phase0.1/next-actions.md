# Next Actions

## Recommended Order

1. Fix GPU/driver access
   - `nvidia-smi` must work.
   - A CUDA torch environment should report `torch.cuda.is_available() == True`.
   - Without this, VLN-DUET `.cuda()` calls cannot run.

2. Build/install MatterSim
   - Prefer a controlled Docker/EGL setup if Docker permissions and NVIDIA runtime are available.
   - Otherwise build in user space only after OpenCV, GLM, epoxy/OpenGL, and compiler dependencies are available.
   - Do not use sudo/package installation without admin approval.

3. Populate HuggingFace cache
   - Need `bert-base-uncased` tokenizer and config.
   - Pre-download into a readable cache or allow network during eval startup.

4. Decide feature path strategy
   - No-source-edit path: keep `features=vitbase`, symlink default feature filename to CLIP B/16, pass `--image_feat_size 512`, use B/16 checkpoint.
   - Cleaner path: add a tiny parser mapping for `clip_vit-b16` and `clip_vit-h14`, then pass explicit feature names and dimensions.

5. Re-run smoke
   - Use `PYTHONPATH=.` from `map_nav_src`.
   - Use batch size 1.
   - Use `--test`, not `--eval_first`.

## Current Largest Blocker

The largest blocker is not data/checkpoint layout anymore. It is runtime capability:

```text
MatterSim missing + GPU/.cuda() unavailable
```

Data layout and checkpoint compatibility for CLIP B/16 are close enough for a next smoke attempt once these runtime blockers are fixed.
