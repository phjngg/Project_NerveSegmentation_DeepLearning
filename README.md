
# Nerve Segmentation Using TransUNet

Deep learning project exploring the TransUNet architecture and evaluating its performance on nerve segmentation in ultrasound images.

## Project Overview

This project combines an in-depth study of TransUNet with practical experiments in medical image segmentation.

The objectives were to:
- Understand the architecture and working process of TransUNet.
- Study how CNN, Transformer, and U-Net-style Decoder components work together.
- Apply TransUNet to binary nerve segmentation using ultrasound images.
- Investigate how fine-tuning strategies and encoder learning rates affect segmentation performance.

## Dataset & Preprocessing

- Dataset: 300 nerve ultrasound images with ground-truth annotations
- Task: Binary Semantic Segmentation (Nerve vs. Background)
- Train/Test Split: 80/20 (240/60 images)
- Random Seed: 1
- Input Size: 224 × 224 pixels

Preprocessing included:
- Binary mask generation from JSON annotations
- Center cropping
- Image and mask resizing
- Pixel value scaling to [0, 1]

## Model Architecture

The project focused on TransUNet, a hybrid CNN–Transformer architecture for medical image segmentation.

Three main components were studied:

1. **CNN Encoder (ResNet)** — Extracts local visual features such as textures, edges, and spatial patterns.
2. **Transformer Encoder (ViT)** — Uses self-attention to capture global context and relationships between image regions.
3. **U-Net-style Decoder** — Restores spatial resolution and combines intermediate features through skip connections to generate segmentation masks.

The study also covered the end-to-end workflow, including feature extraction, patch embedding, self-attention, feature reconstruction, and segmentation output.

## Experimental Design

Four configurations were evaluated by varying two factors:

- Fine-tuning Strategy: Full vs. Partial-6
- Encoder Learning Rate Multiplier: 1.0 vs. 0.1

Other training conditions were kept consistent to examine how these factors affected segmentation performance.

## Evaluation

The primary evaluation metric was Mean Per-image Dice Score, which measures the overlap between predicted nerve masks and ground-truth masks.

Mean Batch-level Dice Score was also reported as a secondary metric.

## Results

| Experiment | Fine-tuning | Encoder LR Multiplier | Mean Per-image Dice |
|---|---|---|---|
| 1 | Full | 1.0 | 81.02% |
| 2 | Full | 0.1 | 78.47% |
| 3 | Partial-6 | 1.0 | 75.30% |
| 4 | Partial-6 | 0.1 | 76.20% |

Full fine-tuning with an encoder learning rate multiplier of 1.0 achieved the highest Dice Score of 81.02%.

The results suggest that updating all model weights may help TransUNet adapt to ultrasound image characteristics, although further experiments are needed to assess generalizability.

## Tools & Concepts

- Deep Learning
- Medical Image Segmentation
- Convolutional Neural Networks
- Vision Transformers
- TransUNet
- Transfer Learning
- Fine-tuning
- Dice Score

## Key Learning

This project strengthened my understanding of:
- Hybrid CNN–Transformer architectures
- The role of local and global features in medical image segmentation
- Self-attention and skip connections
- Transfer learning and fine-tuning strategies
- Experimental design and controlled comparisons
- Quantitative and qualitative segmentation evaluation

## Project Materials

- Presentation
- Full Project Report
- Experiment Code (if available)
- Segmentation Results
