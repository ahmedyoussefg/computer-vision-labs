# Lab 02 — Homography & Panorama Stitching

## Overview

This lab covers **planar homographies** with two major applications: **Augmented Reality (AR) video overlay** and **image stitching/panorama creation**. We implement core algorithms from scratch including homography estimation, RANSAC, inverse warping, and bilinear interpolation.

---

## Contents

| File | Description |
|------|-------------|
| `CV_Lab2.ipynb` | Complete notebook with code, explanations, and results |

---

## Part 1: Augmented Reality with Planar Homographies

Replace a book cover detected in a video with an AR overlay from another video source.

### Pipeline

```
Book Cover Image + Video Frame
        │
        ├──► SIFT Feature Detection & Matching
        │        │
        │        └──► Lowe's Ratio Test (filter ambiguous matches)
        │
        ├──► Homography Estimation (Manual Ax = b)
        │
        ├──► Book Corner Detection (project corners via H)
        │
        ├──► AR Source Video Frame Cropping
        │
        └──► Warp AR Frame onto Book Region ──► Final AR Video Output
```

### Key Techniques
- **SIFT keypoint detection** — scale-invariant feature extraction
- **KNN matching + Lowe's ratio test** — robust correspondence filtering
- **Homography computation** — solving the linear system $Ax = b$ with $h_{33} = 1$
- **Homography verification** — project points and visualize accuracy
- **Perspective warping** — overlay AR content onto detected planar surface
- **Video processing** — frame-by-frame AR composition with audio

---

## 🧪 Part 2: Image Stitching & Panorama Creation

Stitch multiple images into a seamless panorama using homography estimation and image warping.

### Pipeline

```
Image Pair (Source + Destination)
        │
        ├──► SIFT Feature Detection & KNN Matching
        │
        ├──► Homography Estimation (3 Methods):
        │        ├──► Least Squares (Ax = b, h₃₃ = 1)
        │        ├──► SVD / Direct Linear Transform (DLT)
        │        └──► RANSAC (iterative robust estimation)
        │
        ├──► Inverse Warping + Bilinear Interpolation
        │
        └──► Mosaic Creation ──► Final Panorama
```

### Homography Estimation Methods

| Method | Description |
|--------|-------------|
| **Least Squares** | Closed-form solution with $h_{33}=1$ constraint |
| **SVD / DLT** | Direct Linear Transform using singular value decomposition |
| **RANSAC** | Iterative sampling of 4 points, robust to outliers |

### Key Techniques
- **Bilinear sampling** — sub-pixel interpolation for smooth warping
- **Inverse warping** — map destination pixels back to source for artifact-free results
- **Mosaic creation** — compute bounding box, warp source, overlay destination
- **Multi-image stitching** — chain pairwise stitches for 3+ image panoramas

### Test Cases
- Book cover → video frame (AR)
- Two-image panoramas (parks, landscapes)
- Three-image panoramas (sequential stitching)

---

## 🛠️ Dependencies

```
opencv-python
numpy
matplotlib
```

## 🚀 How to Run

1. Open `CV_Lab2.ipynb` in Jupyter Notebook or Google Colab
2. Update the image/video paths to point to your local/drive files
3. Run all cells sequentially
