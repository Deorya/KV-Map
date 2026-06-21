# Data Layout Alignment

## VLN-DUET Expected Layout

`map_nav_src/r2r/parser.py` expects:

```text
<root_dir>/R2R/annotations
<root_dir>/R2R/connectivity
<root_dir>/R2R/features
<root_dir>/R2R/trained_models
```

The parser hardcodes:

```python
ft_file_map = {
    'vitbase': 'pth_vit_base_patch16_224_imagenet.hdf5',
}
args.connectivity_dir = os.path.join(ROOTDIR, 'R2R', 'connectivity')
args.anno_dir = os.path.join(ROOTDIR, 'R2R', 'annotations')
```

## Symlink Layout Created

No large files were copied. The following symlinks were created under:

```text
/mnt/disk/deorya/workspace/KV_Map/baselines/VLN-DUET/datasets/R2R
```

Top level:

```text
annotations -> /mnt/disk/deorya/data/datasets/ScaleVLN/r2r_preprocess_data/annotations
connectivity -> /mnt/disk/deorya/data/datasets/ScaleVLN/r2r_preprocess_data/connectivity_mp3d
features/
trained_models/
```

Features:

```text
clip_vit-b16_mp3d_original.hdf5 -> /mnt/disk/deorya/data/datasets/ScaleVLN/features/clip_vit-b16_mp3d_original.hdf5
clip_vit-h14_mp3d_original.hdf5 -> /mnt/disk/deorya/data/datasets/ScaleVLN/features/clip_vit-h14_mp3d_original.hdf5
pth_vit_base_patch16_224_imagenet.hdf5 -> /mnt/disk/deorya/data/datasets/ScaleVLN/features/clip_vit-b16_mp3d_original.hdf5
```

Checkpoints:

```text
best_val_unseen -> /mnt/disk/deorya/data/datasets/ScaleVLN/trained_models/finetune/duet_vit-b16_ft_best_val_unseen
duet_vit-b16_ft_best_val_unseen -> /mnt/disk/deorya/data/datasets/ScaleVLN/trained_models/finetune/duet_vit-b16_ft_best_val_unseen
duet_vit-h14_ft_best_val_unseen -> /mnt/disk/deorya/data/datasets/ScaleVLN/trained_models/finetune/duet_vit-h14_ft_best_val_unseen
```

The `pth_vit_base_patch16_224_imagenet.hdf5` symlink is a compatibility alias, not a semantic match. It points to CLIP ViT-B/16 features so that stock parser can resolve a file when `--features vitbase` is used. It must be paired with `--image_feat_size 512`.

## Annotation Compatibility

Available annotation files include:

```text
R2R_train_enc.json
R2R_val_train_seen_enc.json
R2R_val_seen_enc.json
R2R_val_unseen_enc.json
R2R_test_enc.json
```

These names match the VLN-DUET R2R loader for BERT tokenization.

## Connectivity Compatibility

ScaleVLN directory name is `connectivity_mp3d`; VLN-DUET expects `R2R/connectivity`. The symlink maps:

```text
R2R/connectivity -> connectivity_mp3d
```

It contains 90 MP3D connectivity JSON files, plus `scans.txt`.

## Parser Path Check

With:

```text
--root_dir /mnt/disk/deorya/workspace/KV_Map/baselines/VLN-DUET/datasets
--features vitbase
--image_feat_size 512
```

Parser paths exist:

```text
img_ft_file True
connectivity_dir True
anno_dir True
image_feat_size 512
```
