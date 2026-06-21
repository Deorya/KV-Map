# Conda Environment

## Isolation Choice

Existing envs were left untouched:

- `base`
- `FlyLoRA`
- `TANGO`
- `openclaw`

`conda create -n vlnduet ...` failed because configured env directories were not writable:

```text
NoWritableEnvsDirError:
  - /mnt/disk/deorya/.conda/envs
  - /mnt/disk/deorya/miniconda3/envs
```

Created a path-based workspace env instead:

```text
/mnt/disk/deorya/workspace/KV_Map/.conda-envs/vlnduet
```

Also used workspace package cache:

```text
/mnt/disk/deorya/workspace/KV_Map/.conda-pkgs
```

These are runtime artifacts and should not be committed.

## Installed Environment

Python:

```text
Python 3.8.5
```

Installed project dependencies:

- `numpy==1.20.3`
- `jsonlines==2.0.0`
- `easydict==1.9`
- `Shapely==1.7.1`
- `h5py==2.10.0`
- `networkx==2.5.1`
- `tensorboardX==2.4.1`
- `transformers==4.30.0`
- `line_profiler==5.0.2`
- `torch==1.7.1+cpu`
- `protobuf==3.20.3`

`protobuf` had to be pinned to `3.20.3` because `tensorboardX==2.4.1` fails with newer protobuf generated descriptor checks.

## Import Check

```text
{'numpy': True, 'torch': True, 'transformers': True, 'h5py': True, 'jsonlines': True, 'easydict': True, 'shapely': True, 'networkx': True, 'tensorboardX': True, 'line_profiler': True, 'MatterSim': False}
```

Versions:

```text
torch 1.7.1+cpu
cuda_available False
torch_cuda None
transformers 4.30.0
h5py 2.10.0
networkx 2.5.1
numpy 1.20.3
tensorboardX 2.4.1
protobuf 3.20.3
```

## `main_nav.py --help`

Without `PYTHONPATH`, the script cannot find sibling package `utils`:

```text
ModuleNotFoundError: No module named 'utils'
```

With `PYTHONPATH=.` from `map_nav_src`, import progresses to MatterSim:

```text
ModuleNotFoundError: No module named 'MatterSim'
```

## Torch Version Risk

Original VLN-DUET requires `torch==1.7.1+cu101`. Because GPU driver access is currently broken, this round installed `torch==1.7.1+cpu` only to validate Python import and script parsing. This is not sufficient for actual eval because the VLN-DUET agent calls `.cuda()`.
