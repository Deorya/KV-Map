# R2R Eval Check

## 相关脚本与入口

- `README.md`
  - 明确 Fine-tuning & Evaluation 使用 `cd map_nav_src && bash scripts/run_r2r.sh`。
- `map_nav_src/scripts/run_r2r.sh`
  - 定义 R2R 训练和测试命令。
  - 训练命令含 `--eval_first`，但随后仍会进入训练循环，不适合作为 Phase 0 eval。
  - 测试命令含 `--resume_file ... --test --submit`，这是当前最接近纯 eval 的入口。
- `map_nav_src/r2r/main_nav.py`
  - `main()` 根据 `args.test` 选择 `valid()` 或 `train()`。
  - `--test` 为 true 时调用 `valid()`，不会进入训练循环。
- `map_nav_src/r2r/parser.py`
  - 定义 R2R 默认数据、feature、checkpoint 相关参数和路径。
- `map_nav_src/r2r/env.py`
  - R2R batch environment，依赖 `MatterSim`、connectivity graph 和 image feature HDF5。
- `map_nav_src/r2r/agent.py`
  - `GMapNavAgent` eval rollout、global map/local panorama feature 构建和 action selection。

## 推荐 R2R Eval 命令

不建议使用 `run_r2r.sh` 里的训练段 `--eval_first`，因为它 eval 后继续训练。

更推荐使用 test 段逻辑，命令形态如下：

```bash
cd /mnt/disk/deorya/workspace/KV_Map/baselines/VLN-DUET/map_nav_src
CUDA_VISIBLE_DEVICES=0 python r2r/main_nav.py \
  --root_dir ../datasets \
  --dataset r2r \
  --output_dir ../datasets/R2R/exprs_map/eval/duet-vitbase \
  --world_size 1 \
  --seed 0 \
  --tokenizer bert \
  --enc_full_graph \
  --graph_sprels \
  --fusion dynamic \
  --expert_policy spl \
  --train_alg dagger \
  --num_l_layers 9 \
  --num_x_layers 4 \
  --num_pano_layers 2 \
  --max_action_len 15 \
  --max_instr_len 200 \
  --batch_size 8 \
  --features vitbase \
  --image_feat_size 768 \
  --angle_feat_size 4 \
  --resume_file ../datasets/R2R/trained_models/best_val_unseen \
  --test \
  --submit
```

如果只想验证 val splits，不想生成 test submit，可去掉 `--submit`。但代码仍会构建 train env 和 val env，因此 `R2R_train_enc.json` 仍会被读取。

## 默认资源路径

`map_nav_src/r2r/parser.py` 里 `--root_dir` 默认是 `../datasets`，相对 `map_nav_src`：

- annotations：`../datasets/R2R/annotations`
  - `R2R_train_enc.json`
  - `R2R_val_train_seen_enc.json`
  - `R2R_val_seen_enc.json`
  - `R2R_val_unseen_enc.json`
  - `R2R_test_enc.json` when `--submit`
- connectivity：`../datasets/R2R/connectivity`
- image features：`../datasets/R2R/features/pth_vit_base_patch16_224_imagenet.hdf5`
- checkpoint：`../datasets/R2R/trained_models/best_val_unseen`
- optional scan data path in parser：`../datasets/Matterport3D/v1_unzip_scans`

注意：R2R env 初始化实际只传了 `connectivity_dir`，没有把 `scan_data_dir` 传进 `EnvBatch`。但 `MatterSim` 模块本身仍然必须存在。

## 服务器现有资源

VLN-DUET 默认目录：

- `/mnt/disk/deorya/workspace/KV_Map/baselines/VLN-DUET/datasets`：不存在。

可复用但需对齐的 ScaleVLN 资源：

- R2R annotations：
  - `/mnt/disk/deorya/data/datasets/ScaleVLN/r2r_preprocess_data/annotations/R2R_train_enc.json`
  - `/mnt/disk/deorya/data/datasets/ScaleVLN/r2r_preprocess_data/annotations/R2R_val_train_seen_enc.json`
  - `/mnt/disk/deorya/data/datasets/ScaleVLN/r2r_preprocess_data/annotations/R2R_val_seen_enc.json`
  - `/mnt/disk/deorya/data/datasets/ScaleVLN/r2r_preprocess_data/annotations/R2R_val_unseen_enc.json`
  - `/mnt/disk/deorya/data/datasets/ScaleVLN/r2r_preprocess_data/annotations/R2R_test_enc.json`
- connectivity：
  - `/mnt/disk/deorya/data/datasets/ScaleVLN/r2r_preprocess_data/connectivity_mp3d`
  - `scans.txt` 显示 90 个 MP3D scan。
- Matterport3D scans：
  - `/mnt/disk/deorya/data/datasets/Matterport3D/v1/scans`
  - 总目录约 `1.2T`。
- features：
  - `/mnt/disk/deorya/data/datasets/ScaleVLN/features/clip_vit-b16_mp3d_original.hdf5`，约 `547M`，样例 shape `(36, 512)`。
  - `/mnt/disk/deorya/data/datasets/ScaleVLN/features/clip_vit-h14_mp3d_original.hdf5`，约 `1.1G`，样例 shape `(36, 1024)`。
  - feature 总目录约 `37G`。
- checkpoints：
  - `/mnt/disk/deorya/data/datasets/ScaleVLN/trained_models/finetune/duet_vit-b16_ft_best_val_unseen`，约 `2.1G`。
  - `/mnt/disk/deorya/data/datasets/ScaleVLN/trained_models/finetune/duet_vit-h14_ft_best_val_unseen`，约 `2.1G`。
  - `/mnt/disk/deorya/data/datasets/ScaleVLN/trained_models/pretrain/duet_vit-b16_model_step_140000.pt`，约 `1.0G`。
  - checkpoint 总目录约 `6.0G`。

## 缺失或未对齐资源

- Matterport3D Simulator Python module：未找到 `MatterSim*.so`，import check 为缺失。
- VLN-DUET 默认 image feature：未找到 `pth_vit_base_patch16_224_imagenet.hdf5`。
- VLN-DUET 默认 R2R checkpoint：未找到 `../datasets/R2R/trained_models/best_val_unseen`。
- HuggingFace `bert-base-uncased` cache：未在 `/mnt/disk/deorya/.cache/huggingface` 找到 config/tokenizer。
- GPU driver：`nvidia-smi` 当前不可用。

## 轻量验证结果

- `bash -n map_nav_src/scripts/run_r2r.sh`：通过。
- `python r2r/main_nav.py --help` in base：失败，缺 `numpy`。
- `conda run -n FlyLoRA python r2r/main_nav.py --help`：失败，缺 `tensorboardX`。还未执行到 MatterSim/data/checkpoint 阶段。
