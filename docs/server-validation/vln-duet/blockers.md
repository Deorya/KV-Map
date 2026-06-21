# Blockers

## 当前是否能直接跑 R2R eval

暂不可以。

## 最小阻塞项与解决顺序

1. 修复运行环境
   - 建议新建隔离环境，不改现有 base/FlyLoRA/TANGO：
     `conda create --name vlnduet python=3.8.5`
   - 按项目要求安装依赖，注意 `torch==1.7.1+cu101` 很旧，可能需要按服务器 driver/CUDA 实际情况调整。
   - 补装代码实际 import 但 requirements 未列出的 `line_profiler`。

2. 修复 GPU/driver
   - 当前 `nvidia-smi` 无法连接 driver。
   - VLN-DUET 模型初始化使用 `.cuda()`，没有 GPU 时不能直接 eval。

3. 安装 Matterport3D Simulator
   - 需要 `MatterSim` Python module。
   - README 要求设置：
     `export PYTHONPATH=Matterport3DSimulator/build:$PYTHONPATH`
   - 当前未找到 `MatterSim*.so`。

4. 对齐 R2R 数据目录
   - VLN-DUET 默认读取 `baselines/VLN-DUET/datasets/R2R/...`，当前该目录不存在。
   - 服务器已有 ScaleVLN R2R annotations/connectivity，可通过 `--root_dir` 或软链接方式复用，但不要直接复制大文件。

5. 对齐 image features 和 checkpoint
   - 默认 feature 是 `R2R/features/pth_vit_base_patch16_224_imagenet.hdf5`，默认 `image_feat_size=768`。
   - 服务器已有 ScaleVLN CLIP features：
     - ViT-B/16 shape `(36, 512)`
     - ViT-H/14 shape `(36, 1024)`
   - 这些不匹配 VLN-DUET 默认 768 维配置；如果使用 ScaleVLN checkpoint，需要确认模型配置、feature 维度和 checkpoint key 完全兼容。

6. 准备 checkpoint
   - 官方脚本默认：`../datasets/R2R/trained_models/best_val_unseen`
   - 当前未找到该路径。
   - 服务器已有 ScaleVLN finetune checkpoint，但尚未验证可被 VLN-DUET `Seq2SeqAgent.load()` 直接加载。

7. 准备 HuggingFace cache
   - `bert-base-uncased` tokenizer/config 不在本机默认 HF cache。
   - 离线运行前需预下载或设置可用 cache。

8. 再做最小 eval 启动测试
   - 环境、MatterSim、feature、checkpoint 对齐后，先用 `--batch_size 1` 做启动验证。
   - 不要使用 `--eval_first` 训练段；使用 `--test` 分支。

## Git/提交阻塞

workspace 根目录 `/mnt/disk/deorya/workspace/KV_Map` 当前不是有效 git 仓库，`.git` 是只读空目录。普通 `git status`、`git checkout -b server/vln-duet-phase0`、`git init` 均失败。因此本次无法用普通根仓库方式创建分支、提交或 push。
