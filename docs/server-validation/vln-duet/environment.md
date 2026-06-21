# Environment Check

## OS / Host

- Host kernel：`Linux zyserver 6.8.0-90-generic #91~22.04.1-Ubuntu SMP PREEMPT_DYNAMIC Thu Nov 20 15:20:45 UTC 2 x86_64`
- OS：Ubuntu 22.04.5 LTS

## GPU / CUDA

- `nvidia-smi` 结果：失败。
- 报错：`NVIDIA-SMI has failed because it couldn't communicate with the NVIDIA driver.`
- 影响：VLN-DUET 的 agent/model 初始化里直接调用 `.cuda()`，当前 GPU/driver 状态下不能直接跑 eval。

## Python / Conda

- 当前默认 Python：`Python 3.13.9`
- 当前 conda：`conda 25.9.1`
- 当前 conda env：
  - `base`：active，`/mnt/disk/deorya/miniconda3`
  - `FlyLoRA`
  - `TANGO`
  - `openclaw`
- 未发现 README 建议的 `vlnduet` 环境。

## VLN-DUET README 依赖要求

README 建议：

- Python `3.8.5`
- `pip install -r requirements.txt`
- `torch==1.7.1+cu101`
- Matterport3D Simulator，并设置 `PYTHONPATH=Matterport3DSimulator/build:$PYTHONPATH`

`requirements.txt`：

- `jsonlines==2.0.0`
- `tqdm==4.62.0`
- `easydict==1.9`
- `Shapely==1.7.1`
- `h5py==2.10.0`
- `torch==1.7.1+cu101`
- `networkx==2.5.1`
- `numpy==1.20.3`
- `tensorboardX==2.4.1`
- `transformers==4.30.0`

额外代码层依赖：

- `map_nav_src/r2r/agent.py` import 了 `line_profiler`，但它不在 `requirements.txt` 中。
- `map_nav_src/r2r/env.py` import 了 `MatterSim`，需要 Matterport3D Simulator 的 Python module。
- `map_nav_src/models/vlnbert_init.py` 调用 `AutoTokenizer.from_pretrained('bert-base-uncased')` 和 `PretrainedConfig.from_pretrained('bert-base-uncased')`，需要 HuggingFace cache 或网络。

## 当前环境检查结果

base 环境关键包：

```text
{'numpy': False, 'torch': False, 'transformers': False, 'h5py': False, 'jsonlines': False, 'easydict': False, 'shapely': False, 'networkx': False, 'tensorboardX': False, 'MatterSim': False, 'line_profiler': False}
```

FlyLoRA 环境：

```text
torch 2.4.0+cu121
cuda_available False
torch_cuda 12.1
transformers 4.44.0
h5py 3.12.1
networkx 3.2.1
{'torch': True, 'transformers': True, 'h5py': True, 'jsonlines': False, 'easydict': False, 'shapely': False, 'networkx': True, 'tensorboardX': False, 'MatterSim': False, 'line_profiler': False}
```

TANGO 环境：

```text
torch 2.10.0+cu128
cuda_available False
torch_cuda 12.8
networkx 3.4.2
```

结论：当前没有可直接运行 VLN-DUET R2R eval 的 conda 环境。
