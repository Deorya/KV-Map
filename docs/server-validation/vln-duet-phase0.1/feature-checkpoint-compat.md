# Feature / Checkpoint Compatibility

## Parser Feature Support

Stock VLN-DUET R2R parser supports only:

```text
features=vitbase -> pth_vit_base_patch16_224_imagenet.hdf5
```

Trying:

```text
--features clip_vit-b16 --image_feat_size 512
```

raises:

```text
KeyError('clip_vit-b16')
```

Therefore, without source edits, the only viable feature string is still `vitbase`. For CLIP B/16, this round created a symlink from the expected `vitbase` filename to the CLIP B/16 HDF5 and uses `--image_feat_size 512`.

## HDF5 Feature Files

CLIP ViT-B/16:

```text
path: /mnt/disk/deorya/data/datasets/ScaleVLN/features/clip_vit-b16_mp3d_original.hdf5
size: 547M
num_keys: 10567
sample key: 17DRP5sb8fy_00ebbf3782c64d74aaf7dd39cd561175
shape: (36, 512)
dtype: float64
```

CLIP ViT-H/14:

```text
path: /mnt/disk/deorya/data/datasets/ScaleVLN/features/clip_vit-h14_mp3d_original.hdf5
size: 1.1G
num_keys: 10567
sample key: 17DRP5sb8fy_00ebbf3782c64d74aaf7dd39cd561175
shape: (36, 1024)
dtype: float64
```

VLN-DUET feature lookup uses key:

```python
key = f"{scan}_{viewpoint}"
```

The first 10 `R2R_val_unseen_enc.json` start viewpoints were found in the CLIP B/16 HDF5, so key format is compatible.

Note: dtype is `float64`, but `ImageFeaturesDB.get_image_feature()` converts to `np.float32` after slicing, so dtype is not a blocker.

## Checkpoint Structure

ViT-B/16 finetune checkpoint:

```text
path: /mnt/disk/deorya/data/datasets/ScaleVLN/trained_models/finetune/duet_vit-b16_ft_best_val_unseen
top_keys: ['vln_bert', 'critic']
vln_bert keys: ['epoch', 'state_dict', 'optimizer']
critic keys: ['epoch', 'state_dict', 'optimizer']
vln_bert_epoch: 33501
state_dict_len: 423
img_linear.weight: (768, 512)
```

This matches 512-d image features.

ViT-H/14 finetune checkpoint:

```text
path: /mnt/disk/deorya/data/datasets/ScaleVLN/trained_models/finetune/duet_vit-h14_ft_best_val_unseen
top_keys: ['vln_bert', 'critic']
vln_bert_epoch: 42501
state_dict_len: 423
module.vln_bert.img_embeddings.img_linear.weight: (768, 1024)
```

This matches 1024-d image features.

The H/14 checkpoint uses `module.` prefixes. VLN-DUET `Seq2SeqAgent.load()` has logic to add/remove `module.` prefixes when model keys and checkpoint keys differ, so this is probably loadable.

## Recommended No-Source-Edit B/16 Command Shape

If GPU, MatterSim, and HuggingFace cache are fixed, the lowest-friction command should use the B/16 alias:

```bash
cd /mnt/disk/deorya/workspace/KV_Map/baselines/VLN-DUET/map_nav_src
PYTHONPATH=. /mnt/disk/deorya/workspace/KV_Map/.conda-envs/vlnduet/bin/python r2r/main_nav.py \
  --root_dir ../datasets \
  --dataset r2r \
  --output_dir ../datasets/R2R/exprs_map/eval/phase0_1_smoke \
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
  --batch_size 1 \
  --features vitbase \
  --image_feat_size 512 \
  --angle_feat_size 4 \
  --resume_file ../datasets/R2R/trained_models/best_val_unseen \
  --test
```

Risk: `features=vitbase` is now an alias for CLIP B/16 via symlink, not the original VLN-DUET `vitbase` feature.
