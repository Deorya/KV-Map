# VLN-DUET Phase 0 Server Validation

## 验证目标

本次只做 `Spatially Anchored KV-map for R2R/RxR` 的 Phase 0 代码层验证：clone 并阅读 VLN-DUET，确认是否可以先跑 R2R eval。未启动完整训练，未编写或修改 KV-map 代码。

## 仓库状态

- VLN-DUET clone 路径：`/mnt/disk/deorya/workspace/KV_Map/baselines/VLN-DUET`
- 远端：`https://github.com/cshizhe/VLN-DUET.git`
- 分支：`main`
- commit hash：`93e8b233164bc079a6db48b8a0a78d123ec8de41`
- 最近一次提交：`Merge pull request #18 from cshizhe/dependabot/pip/transformers-4.30.0`
- 最近一次提交时间：2023-06-27

## 结论

暂不可以直接跑 VLN-DUET 的 R2R eval。

代码层面明确支持 R2R eval：入口是 `map_nav_src/r2r/main_nav.py`，脚本是 `map_nav_src/scripts/run_r2r.sh` 的 `--test --submit` 命令。但当前服务器不能直接执行，主要阻塞是：

1. 当前 workspace 根目录不是有效 git 仓库，`.git` 是只读空目录，无法按普通方式创建分支/提交。
2. 默认 Python 环境缺少 VLN-DUET 依赖；已有 conda 环境也不完整。
3. `nvidia-smi` 无法连接 NVIDIA driver，而代码中模型 `.cuda()` 是硬依赖。
4. 未找到 Matterport3D Simulator 的 `MatterSim` Python 模块。
5. VLN-DUET 默认 `../datasets` 目录不存在，默认 image feature 和 checkpoint 路径缺失。
6. 服务器有 ScaleVLN 相关 R2R 数据、CLIP features 和 DUET checkpoint，但它们不等同于 VLN-DUET 默认 `vitbase` 768 维特征与官方 checkpoint 布局，需要额外适配或验证。

整体判断：DUET 卡住主要是环境/资源路径/特征与 checkpoint 对齐问题，不是当前代码阅读阶段发现的 R2R eval 入口缺失问题。
