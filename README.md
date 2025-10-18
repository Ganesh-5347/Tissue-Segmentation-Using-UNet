# Tissue-Segmentation-UNet

Automated segmentation of cell nuclei from microscopy images using a U-Net architecture. Identifying nuclei is the starting point for most tissue analyses — counting cells, measuring reactions to treatments, and understanding biological processes at the cellular level.

This project implements both 2D and 3D versions of the U-Net model in PyTorch and trains on microscopy images to predict segmentation masks for nucleus detection.

## Dataset

Source: https://www.kaggle.com/competitions/data-science-bowl-2018

The dataset contains segmented nuclei images across varied conditions — different cell types, magnifications, and imaging modalities. The goal is to detect nuclei to help unlock cures faster by automating cell identification.

## Method

The U-Net encoder-decoder architecture with skip connections captures both spatial context and fine-grained detail. The model takes microscopy images as input and outputs pixel-wise segmentation masks identifying individual nuclei.

## Structure

```
├── Unet.py                    # 2D U-Net architecture
├── 3d_Unet_model_pytorch.py   # 3D U-Net architecture
├── train.py                   # Training script
└── utils.py                   # Data loading and preprocessing utilities
```

## Requirements

- Python 3.6+
- PyTorch
- NumPy, scikit-image, PIL

## Training

```
python train.py
```

Training parameters (image size, batch size, epochs, learning rate) can be configured in `train.py`.
