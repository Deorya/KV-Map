# Smoke Test

## Preconditions Requested

The requested eval smoke test should only run if:

- Python dependencies import.
- `MatterSim` imports.
- GPU `.cuda()` works, or a deliberate non-source workaround exists.
- Data/features/checkpoint paths are aligned.

## Current Status

Python dependencies: mostly ready in `.conda-envs/vlnduet`.

```text
{'numpy': True, 'torch': True, 'transformers': True, 'h5py': True, 'jsonlines': True, 'easydict': True, 'shapely': True, 'networkx': True, 'tensorboardX': True, 'line_profiler': True, 'MatterSim': False}
```

Data/features/checkpoint paths: aligned for CLIP B/16 through symlinks and `--image_feat_size 512`.

MatterSim:

```text
ModuleNotFoundError: No module named 'MatterSim'
```

GPU:

```text
nvidia-smi fails
torch.cuda.is_available() False
```

HuggingFace local cache:

```text
bert-base-uncased tokenizer/config local_files_only failed
```

## Pre-Smoke Import Test

Command:

```bash
cd /mnt/disk/deorya/workspace/KV_Map/baselines/VLN-DUET/map_nav_src
PYTHONPATH=. /mnt/disk/deorya/workspace/KV_Map/.conda-envs/vlnduet/bin/python r2r/main_nav.py --help
```

Result:

```text
ModuleNotFoundError: No module named 'MatterSim'
```

## Decision

The actual eval smoke test was not run. Running it now would fail before data/checkpoint loading at `import MatterSim`, and later would fail at `.cuda()` even if MatterSim were present.

R2R eval smoke did not start.
