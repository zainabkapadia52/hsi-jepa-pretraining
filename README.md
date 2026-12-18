# self-supervised-hsi

Self-supervised pretraining for **hyperspectral images (HSI)** using **I-JEPA** (Image-based Joint-Embedding Predictive Architecture), adapted from natural images to 144-band hyperspectral data. The encoder learns by predicting the representations of masked image regions, without labels. The learned features are then evaluated with a linear probe on land-cover classification.

- **Dataset:** Houston 2013 (144 spectral bands, 15 land-cover classes)
- **Model:** a ViT-Base encoder and predictor, trained for 300 epochs with an EMA target encoder
- **HSI-specific changes:** per-band normalisation, spectral band dropout and spectral noise augmentations, small 3×3 patches

## Reading list

[`papers/`](papers/README.md) has a list of 20 papers on self-supervised learning for HSI classification (contrastive, masked-band reconstruction, distillation and few-shot methods), each with a short summary. It was the background reading for this project.

## Layout

| Path | Purpose |
|---|---|
| `configs/hyperspec_vitbase_ep300.yaml` | Training config (data, masking, model, optimisation) |
| `main.py`, `main_distributed.py` | Launch pretraining on one or more GPUs |
| `src/` | I-JEPA training loop, ViT model, masking strategies, Houston 2013 dataset and transforms |
| `scripts/download_houston13.py` | Downloads Houston 2013 and cuts it into labelled patches |
| `scripts/compute_hs_stats.py` | Computes the per-band mean and std used for normalisation |
| `scripts/visualize_hsi.py`, `scripts/test_hsi_pipeline.py`, `scripts/train_hsi_sanity.py` | Visual checks and pipeline sanity tests |
| `papers/` | Reading list on self-supervised HSI classification |
| `linear_probe.py` | Extracts frozen encoder features and trains a logistic-regression probe; reports accuracy and a per-class report |

## Run it

```bash
python scripts/download_houston13.py        # set out_dir in the script first
python main.py --fname configs/hyperspec_vitbase_ep300.yaml --devices cuda:0
python linear_probe.py --config configs/hyperspec_vitbase_ep300.yaml \
    --mat houston_data.mat --ckpt <checkpoint.pth.tar>
```

Set `data.root_path` in the config to your dataset folder before training.

Built on Meta's [I-JEPA](https://github.com/facebookresearch/ijepa).
