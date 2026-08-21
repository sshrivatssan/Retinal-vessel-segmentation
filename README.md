# Effectiveness of U-Net Variants for Accurate Retinal Blood Vessel Segmentation from Colour Fundus Images

This repository provides the implementation of a retinal blood vessel segmentation framework based on Attention U-Net, U²-Net, and UNet3+, evaluated across the DRIVE, STARE, and HRF datasets under a common preprocessing, training, and evaluation setting.

## Overview

Retinal blood vessel segmentation enables quantitative analysis of vascular structures from colour fundus images and forms an important component of automated retinal image analysis.

This work investigates three U-Net-based segmentation architectures with different feature aggregation mechanisms: **Attention U-Net**, **U²-Net**, and **UNet3+**. Fundus images are enhanced using green-channel extraction, bilateral filtering, and Contrast Limited Adaptive Histogram Equalization (CLAHE) before segmentation.

The models are trained using a hybrid loss function combining **Structural Similarity (SSIM) loss, Focal Tversky loss, and Binary Cross-Entropy (BCE) loss**.

## Datasets

Experiments are conducted on three publicly available retinal vessel segmentation datasets.

### DRIVE

The **Digital Retinal Images for Vessel Extraction (DRIVE)** dataset contains **40 colour fundus images** with corresponding manual vessel annotations. The official dataset partition consists of **20 training and 20 testing images**. For model selection, **20% of the official training images are reserved for validation**.

### STARE

The **Structured Analysis of the Retina (STARE)** dataset contains **20 colour fundus images** with manually annotated retinal vessels, including both normal and pathological cases. The dataset is divided into **70% training, 15% validation, and 15% testing**.

### HRF

The **High-Resolution Fundus (HRF)** dataset contains **45 high-resolution retinal fundus images**, comprising healthy, diabetic retinopathy, and glaucoma cases. The dataset is divided into **70% training, 15% validation, and 15% testing**.

## Methodology

The overall framework for retinal blood vessel segmentation is illustrated below.

<p align="center">
  <img src="images/block_diagram.png" alt="Overall framework for retinal blood vessel segmentation" width="850">
</p>

### 1. Image Preprocessing

Each colour fundus image is resized to **256 × 256** pixels, followed by **green-channel extraction**, **bilateral filtering**, and **Contrast Limited Adaptive Histogram Equalization (CLAHE)**. Bilateral filtering is applied with a filter diameter of `5` and sigma values of `75, 75`, while CLAHE uses a clip limit of `3.0` and a tile grid size of `8 × 8`. The processed image is then normalized to **[0, 1]** and used as the single-channel input to the segmentation network.

### 2. Segmentation Models

Three encoder-decoder architectures—**Attention U-Net, U²-Net, and UNet3+**—are implemented and evaluated under a common experimental framework. Each model operates on a single-channel **256 × 256** preprocessed fundus image and produces a pixel-wise retinal vessel segmentation map. The implementations incorporate batch normalization and **ELU activation** within the convolutional blocks.

#### Attention U-Net

The implemented Attention U-Net uses a four-level encoder-decoder architecture with **attention gates incorporated into the skip connections**. These gates selectively refine encoder features using information from the corresponding decoder stage before feature concatenation, allowing the network to emphasize vessel-relevant regions during reconstruction.

#### U²-Net

The implemented U²-Net employs nested **Residual U-blocks (RSU)** to capture retinal vessel features at multiple receptive-field scales. The architecture combines multi-scale feature extraction with residual connections, while deeper **RSU4F blocks use dilated convolutions** to capture contextual information without additional spatial downsampling.

#### UNet3+

The implemented UNet3+ uses a five-level encoder together with **full-scale skip connections**. Each decoder stage aggregates features from multiple encoder and decoder resolutions, enabling the simultaneous integration of fine spatial vessel information and higher-level contextual representations. The multi-scale features are resized to a common resolution and fused before generating the final vessel segmentation map.

### 3. Hybrid Loss Function

All three segmentation models are optimized using a hybrid loss function combining **Structural Similarity (SSIM) loss**, **Focal Tversky loss**, and **Binary Cross-Entropy (BCE) loss**:

$$
L = 0.4L_{\mathrm{SSIM}} + 0.4L_{\mathrm{FT}} + 0.2L_{\mathrm{BCE}}
$$

The Focal Tversky component uses $\alpha = 0.3$ to weight false positives and $\beta = 0.7$ to weight false negatives, with a focal exponent of $\gamma = 0.75$. The combined objective provides structural, overlap-based, and pixel-level supervision for retinal vessel segmentation.

## Experimental Setup

All three architectures are trained and evaluated using a common experimental configuration. For each model, the model state with the lowest validation loss is retained for evaluation.

| Parameter | Value |
|---|---|
| Input size | 256 × 256 |
| Input channels | 1 |
| Batch size | 1 |
| Epochs | 100 |
| Optimizer | Adam |
| Learning rate | 1 × 10⁻⁴ |
| Prediction threshold | 0.45 |
| Random seed | 42 |

## Results

The test-set segmentation performance of Attention U-Net, U²-Net, and UNet3+ across DRIVE, STARE, and HRF is summarized below.

| Dataset | Model | Dice | MCC | Accuracy | Precision | Sensitivity | Specificity | AUC | SSIM | IoU |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| DRIVE | Attention U-Net | 0.6813 | 0.6522 | 0.9460 | 0.7041 | **0.6600** | 0.9734 | **0.9110** | 0.5905 | 0.5167 |
| DRIVE | U²-Net | 0.7065 | 0.6888 | 0.9544 | 0.8094 | 0.6268 | 0.9858 | 0.8702 | 0.6607 | 0.5462 |
| DRIVE | **UNet3+** | **0.7195** | **0.7028** | **0.9564** | **0.8233** | 0.6389 | **0.9868** | 0.9062 | **0.6875** | **0.5619** |
| STARE | Attention U-Net | 0.6965 | 0.6741 | 0.9557 | 0.7412 | 0.6568 | 0.9808 | **0.9253** | 0.6926 | 0.5343 |
| STARE | **U²-Net** | **0.7301** | **0.7085** | 0.9565 | 0.7834 | **0.6836** | 0.9822 | 0.9157 | 0.6735 | **0.5749** |
| STARE | UNet3+ | 0.6890 | 0.6742 | **0.9591** | **0.7937** | 0.6087 | **0.9873** | 0.9168 | **0.7133** | 0.5255 |
| HRF | Attention U-Net | 0.6132 | 0.5878 | 0.9486 | 0.6630 | 0.5704 | 0.9777 | 0.8765 | 0.5311 | 0.4422 |
| HRF | U²-Net | 0.6682 | 0.6484 | 0.9554 | 0.7427 | **0.6073** | 0.9832 | 0.8577 | 0.5763 | 0.5018 |
| HRF | **UNet3+** | **0.7005** | **0.6889** | **0.9599** | **0.8275** | 0.6072 | **0.9894** | **0.9053** | **0.6154** | **0.5390** |

UNet3+ achieves the highest Dice score on **DRIVE (0.7195)** and **HRF (0.7005)**, while U²-Net obtains the highest Dice score on **STARE (0.7301)**.

## Qualitative Results

Representative retinal vessel segmentation outputs from DRIVE, STARE, and HRF are shown below.

### DRIVE

| Input Image | Ground Truth | U²-Net | UNet3+ |
|---|---|---|---|
| ![](images/DRIVE/01_Input.png) | ![](images/DRIVE/02_GroundTruth.png) | ![](images/DRIVE/03_U2Net.png) | ![](images/DRIVE/04_UNet3Plus.png) |

### STARE

| Input Image | Ground Truth | U²-Net | UNet3+ |
|---|---|---|---|
| ![](images/STARE/01_Input.png) | ![](images/STARE/02_GroundTruth.png) | ![](images/STARE/03_U2Net.png) | ![](images/STARE/04_UNet3Plus.png) |

### HRF

| Input Image | Ground Truth | U²-Net | UNet3+ |
|---|---|---|---|
| ![](images/HRF/01_Input.png) | ![](images/HRF/02_GroundTruth.png) | ![](images/HRF/03_U2Net.png) | ![](images/HRF/04_UNet3Plus.png) |


## Repository Structure

The repository is organized as follows:

```text
Retinal-vessel-segmentation/
│
├── notebooks/
│   ├── 01_Retinal_Vessel_Segmentation.ipynb
│   └── 02_Additional_Experiments.ipynb
│
├── images/
│   ├── block_diagram.png
│   ├── DRIVE/
│   ├── STARE/
│   └── HRF/
│
├── README.md
├── LICENSE
```

The `01_Retinal_Vessel_Segmentation.ipynb` notebook contains the main experimental workflow, including dataset preparation, preprocessing, implementation and training of **Attention U-Net, U²-Net, and UNet3+**, and segmentation evaluation. The `02_Additional_Experiments.ipynb` notebook contains the additional experiments associated with the study.

## Publication

**S. Shrivatssan, Gogul I., Mahima N. V., and Malaya Kumar Nath**,  
“Effectiveness of U-Net Variants for Accurate Retinal Blood Vessel Segmentation from Colour Fundus Images,”  
*6th International Conference on Paradigms of Communication, Computing and Data Analytics (PCCDA)*, 2026.

## Citation

If you use this repository or the associated methodology in your research, please cite:

```bibtex
@inproceedings{shrivatssan2026unetvariants,
  title     = {Effectiveness of U-Net Variants for Accurate Retinal Blood Vessel Segmentation from Colour Fundus Images},
  author    = {Shrivatssan, S. and Gogul, I. and Mahima, N. V. and Nath, Malaya Kumar},
  booktitle = {6th International Conference on Paradigms of Communication, Computing and Data Analytics (PCCDA)},
  year      = {2026}
}
```

## License

The source code in this repository is released under the [MIT License](LICENSE).

## Disclaimer

This repository is intended for **research and academic purposes only**. The implementation is not intended for clinical diagnosis or clinical decision-making.
