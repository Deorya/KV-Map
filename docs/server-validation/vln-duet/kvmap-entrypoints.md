# KV-map Entrypoints

本文件只定位未来 KV-map 可能接入的位置，不修改 VLN-DUET 代码。

## Topological Map / Visited Node Features

- 文件：`baselines/VLN-DUET/map_nav_src/models/graph_utils.py`
- 类：`GraphMap`
- 关键字段/函数：
  - `node_positions`
  - `node_embeds`
  - `node_step_ids`
  - `update_graph(self, ob)`
  - `update_node_embed(self, vp, embed, rewrite=False)`
  - `get_node_embed(self, vp)`
  - `get_pos_fts(...)`
- 理由：这是 DUET online topological map 的核心结构。visited/unvisited viewpoint 的节点位置、节点 embedding 和图距离都在这里维护。KV-map 最自然的第一挂点是把 spatially anchored KV 信息附着到 `node_embeds` 或并行的 node-level memory 字段。

## Node Feature 更新位置

- 文件：`baselines/VLN-DUET/map_nav_src/r2r/agent.py`
- 类：`GMapNavAgent`
- 函数：`rollout(...)`
- 关键逻辑：
  - 当前 viewpoint：`gmap.update_node_embed(i_vp, avg_pano_embeds[i], rewrite=True)`
  - unvisited candidate：`gmap.update_node_embed(i_cand_vp, pano_embeds[i, j])`
- 理由：这里每一步把 panorama encoder 输出写回拓扑图节点，是插入 KV-map write/update 的直接位置。

## Global Map 输入模型的位置

- 文件：`baselines/VLN-DUET/map_nav_src/r2r/agent.py`
- 类：`GMapNavAgent`
- 函数：`_nav_gmap_variable(self, obs, gmaps)`
- 关键输出：
  - `gmap_vpids`
  - `gmap_img_embeds`
  - `gmap_step_ids`
  - `gmap_pos_fts`
  - `gmap_visited_masks`
  - `gmap_pair_dists`
  - `gmap_masks`
- 理由：该函数把 `GraphMap` 转成 global branch 的 tensor 输入。KV-map 如果作为 node feature augmentation，可以在这里拼接、投影或替换 `gmap_img_embeds`。

## Candidate / Local View Features

- 文件：`baselines/VLN-DUET/map_nav_src/r2r/env.py`
- 类：`R2RNavBatch`
- 函数：
  - `make_candidate(self, feature, scanId, viewpointId, viewId)`
  - `_get_obs(self)`
- 理由：candidate feature 由 HDF5 image feature 和 angle feature 拼接生成，`obs['candidate']` 是后续 local/global action candidate 的源头。KV-map 若需要给 candidate 引入 spatial anchor 或 retrieval feature，可从这里或 agent 的 panorama variable 构建处接入。

## Panorama / Candidate Tensor 构建

- 文件：`baselines/VLN-DUET/map_nav_src/r2r/agent.py`
- 类：`GMapNavAgent`
- 函数：`_panorama_feature_variable(self, obs)`
- 关键输出：
  - `view_img_fts`
  - `loc_fts`
  - `nav_types`
  - `cand_vpids`
  - `view_lens`
- 理由：这里把 candidate 和 non-candidate views 组织成 panorama encoder 输入。KV-map 若需要影响 candidate visual representation，可在这里接入。

## Local Viewpoint Branch

- 文件：`baselines/VLN-DUET/map_nav_src/r2r/agent.py`
- 类：`GMapNavAgent`
- 函数：`_nav_vp_variable(...)`
- 关键输出：
  - `vp_img_embeds`
  - `vp_pos_fts`
  - `vp_nav_masks`
  - `vp_cand_vpids`
- 理由：这是 local action branch 输入。KV-map 若只想影响当前局部候选动作，可从这里做局部 candidate feature augmentation。

## Action Prediction / Fusion Module

- 文件：`baselines/VLN-DUET/map_nav_src/models/vilmodel.py`
- 类：`GlocalTextPathNavCMT`
- 函数：`forward_navigation_per_step(...)`
- 关键模块：
  - `global_encoder`
  - `local_encoder`
  - `global_sap_head`
  - `local_sap_head`
  - `sap_fuse_linear`
  - `fused_logits`
- 理由：这里融合 global map logits 和 local viewpoint logits，并输出 action logits。KV-map 如果作为决策前的额外 memory/context，最关键的读出位置在 global/local fusion 前后。

## 初步建议

第一实现基座若选择 VLN-DUET，KV-map 初步挂在 topological visited node features 上更稳：优先改 `GraphMap` 的 node memory 表达，以及 `_nav_gmap_variable()` 到 `forward_navigation_per_step()` 的 global branch 输入路径。这样对现有 MatterSim/env/candidate 逻辑侵入较小，也贴合 DUET 的 online topological map 设计。
