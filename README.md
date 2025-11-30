# IC-DefectNCD  
*Semi-Supervised Novel Class Discovery of Wafer Surface Defects via Single-Image Intrinsic Learning*

## Overview  
This repository contains the implementation of **IC-DefectNCD**, a semi-supervised framework for wafer surface defect segmentation and novel class discovery on SEM images in semiconductor manufacturing. The method performs single-image intrinsic learning to robustly detect and categorize both base and unseen defect types under dynamically changing processes and layouts.

## Code and Dataset Release  
The codebase and the **IC-SEM** wafer defect dataset (covering BEOL, DEP, and DPR stages with 15 defect categories) will be publicly released after further cleaning, integration, and anonymization. Please stay tuned for updates.

## Features  
- **Self-Normal-Prototype-Guided Defect Segmentation**  
  Support-free extraction of normal prototypes within each SEM image, followed by prototype-guided reconstruction and residual-based defect localization.

- **Self-Saliency-Driven Adaptive Binarization**  
  Adaptive, image-specific binarization that produces stable defect-centered masks and crops across a wide range of defect saliency levels.

- **Self-Defect-Information-Guided IC Defect Classification**  
  A soft-mask–guided SMG-ViT backbone and teacher–student framework that focuses on defect regions while preserving contextual relationships, enabling reliable representation learning for unseen defects.

- **Semi-Supervised Novel Class Discovery**  
  Semi-supervised k-means automatically estimates the number of unseen classes and supports joint classification of base and novel defect categories.

- **High Performance on IC-SEM Dataset**  
  Achieves **97.30%** pixel-level AUROC for defect segmentation and **88.21%** F1 for novel class discovery on the IC-SEM dataset.

## Usage  
Once released, this repository will include:  
- Training and evaluation scripts for defect segmentation and novel class discovery  
- Pre-trained **IC-DefectNCD** models on the IC-SEM dataset  
- Dataset access, preprocessing, and cross-process evaluation protocols  
- Example configuration files for deployment on real production lines and different SEM tools  

---

Thank you for your interest in **IC-DefectNCD**! Please stay tuned and feel free to star ⭐ this repository.
