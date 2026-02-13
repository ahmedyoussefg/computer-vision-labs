# Lab 04 — Object Detection

## Overview

This lab explores **modern object detection** by implementing, evaluating, and comparing three state-of-the-art architectures: **Faster R-CNN**, **RT-DETR**, and **YOLOv11**. Models are evaluated on **PASCAL VOC** and **COCO** datasets using standard metrics (mAP@50, mAP@50:95).

---

## Contents

| File | Description |
|------|-------------|
| `CV_Lab4.ipynb` | Complete notebook with code, model analysis, and evaluation results |

---

## Model 1: Faster R-CNN (ResNet-50 + FPN)

A **two-stage detector** known for high accuracy.

### Architecture

```
Input Image
    │
    ├──► Backbone: ResNet-50 ──► Feature Pyramid Network (FPN)
    │                                    │
    │                     Multi-scale feature maps (P2–P5)
    │
    ├──► Region Proposal Network (RPN)
    │        │
    │        ├──► Anchor generation (multiple scales & aspect ratios)
    │        └──► Objectness score + bounding box regression
    │
    └──► RoI Head (Detector)
             │
             ├──► RoI Align (crop & resize features)
             ├──► Classification (object class)
             └──► Bounding box refinement
```

### Strengths & Weaknesses
| ✅ Strengths | ❌ Weaknesses |
|-------------|--------------|
| High accuracy (~80% mAP@50) | Slower inference (two-stage) |
| Excellent scale invariance via FPN | Struggles with heavy occlusion |
| Strong transfer learning (COCO → VOC) | Higher computational cost |

---

## 🤖 Model 2: RT-DETR (Real-Time Detection Transformer)

An **efficient transformer-based** detector that combines CNN backbones with deformable attention.

### Architecture

```
Input Image
    │
    ├──► CNN Backbone (feature extraction)
    │
    ├──► AIFI Blocks (intra-scale attention)
    │
    ├──► Cross-Scale Feature Fusion
    │
    └──► Deformable Attention + Object Queries ──► Predictions
```

### Key Innovation
- **End-to-end detection** — no NMS post-processing needed
- **Deformable attention** — reduces quadratic complexity of vanilla transformers
- **Query-based detection** — learnable object queries replace anchor boxes

---

## 🤖 Model 3: YOLOv11 (Nano)

The latest **single-stage detector** optimized for real-time inference.

### Architecture

```
Input Image
    │
    ├──► Backbone
    │        ├──► Conv Blocks (CBS: Conv + BatchNorm + SiLU)
    │        └──► C3k2 Blocks (CSP with small kernels)
    │
    ├──► Neck
    │        ├──► SPFF (Spatial Pyramid Pooling - Fast)
    │        └──► Upsampling + Feature Concatenation
    │
    ├──► C2PSA (Position-Sensitive Attention)
    │
    └──► Detection Head (Multi-Scale: P3, P4, P5)
             ├──► P3: Small objects
             ├──► P4: Medium objects
             └──► P5: Large objects
```

### Key Innovations
| Component | Purpose |
|-----------|---------|
| **C3k2** | Efficient CSP feature extraction with small kernels |
| **C2PSA** | Spatial attention for small/occluded objects |
| **SiLU** | Avoids dead neuron problem of ReLU |
| **SPFF** | Multi-scale pooling for size-invariant detection |

---

## 📊 Evaluation

### Datasets
- **PASCAL VOC 2007** — 20 object classes
- **MS COCO** — 80 object classes

### Metrics
- **mAP@50** — mean Average Precision at IoU threshold 0.50
- **mAP@50:95** — averaged across IoU thresholds 0.50 to 0.95

---

## 🎁 Bonus: Feature Map Visualization

Visualizes intermediate **feature maps** from YOLOv11 at different network stages:
- **Stage 0** — Early edge/texture features
- **Stage 10** — Mid-level attention patterns
- **Stage 22** — Deep semantic features

---

## 🛠️ Dependencies

```
torch
torchvision
torchmetrics
ultralytics
pycocotools
opencv-python
numpy
matplotlib
Pillow
```

## 🚀 How to Run

1. Open `CV_Lab4.ipynb` in Jupyter Notebook or Google Colab (GPU recommended)
2. Run the pip install cells to set up dependencies
3. The notebook will automatically download pretrained model weights
4. Run all cells sequentially
