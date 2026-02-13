# Lab 03 — Stereo Vision

## Overview

This lab implements **stereo vision** algorithms to compute **disparity maps** from rectified stereo image pairs. We implement two approaches — **Block Matching** and **Dynamic Programming** — and compare their results across multiple test cases.

---

## Contents

| File | Description |
|------|-------------|
| `CV_Lab3.ipynb` | Complete notebook with code, explanations, and results |

---

## Part 1: Block Matching

Compute per-pixel disparity by finding the best-matching block in the right image for each pixel in the left image.

### Pipeline

```
Left Image + Right Image (Rectified Pair)
        │
        ├──► For each disparity d = 0 ... max_disparity:
        │        │
        │        ├──► Shift right image by d pixels
        │        │
        │        ├──► Compute pixel-wise cost (SAD or SSD)
        │        │
        │        └──► Aggregate cost over window (Integral Image)
        │
        └──► Winner-Take-All ──► Disparity Map
```

### Key Techniques
- **SAD (Sum of Absolute Differences)** — $\sum |I_L - I_R^{shifted}|$
- **SSD (Sum of Squared Differences)** — $\sum (I_L - I_R^{shifted})^2$
- **Integral image** — efficient $O(1)$ window summation
- **Window size analysis** — comparing $w = 1, 5, 9$ for quality vs. smoothness

### Experiments
Evaluated across **3 stereo pairs** with varying window sizes and cost metrics:

| Window Size | Effect |
|:-----------:|--------|
| $w = 1$ | Noisy but preserves fine detail |
| $w = 5$ | Balanced noise/detail trade-off |
| $w = 9$ | Smooth but loses sharp edges |

---

## 🧪 Part 2: Dynamic Programming

Solve stereo matching as a **shortest-path problem** along each scanline using dynamic programming.

### Pipeline

```
For each scanline (row):
        │
        ├──► Build cost matrix D[i, j]:
        │        ├──► Match: D[i-1, j-1] + (Iₗ[i] - Iᵣ[j])² / σ²
        │        ├──► Skip left:  D[i-1, j] + c₀ (occlusion penalty)
        │        └──► Skip right: D[i, j-1] + c₀ (occlusion penalty)
        │
        ├──► Backtrack optimal path
        │
        └──► Extract left & right disparity maps
```

### Key Concepts
- **Occlusion handling** — pixels visible in one view but not the other get penalty $c_0$
- **Matching cost** — squared intensity difference normalized by $\sigma^2$
- **Backtracking** — recover optimal pixel correspondences from cost matrix
- **Left + Right disparity maps** — dual maps from single DP pass

### Parameters
| Parameter | Value | Description |
|-----------|-------|-------------|
| $\sigma$ | 2.0 | Matching cost normalization |
| $c_0$ | 1.0 | Occlusion penalty |
| $D_{max}$ | 50 | Maximum disparity search range |

---

## 🎁 Bonus: Optimal Path Visualization

Visualizes the **backtracked DP path** through the cost matrix for the middle scanline, showing how left and right pixels are aligned (diagonal = match, vertical/horizontal = occlusion).

---

## 🛠️ Dependencies

```
opencv-python
numpy
matplotlib
```

## 🚀 How to Run

1. Open `CV_Lab3.ipynb` in Jupyter Notebook or Google Colab
2. Update the image paths to point to your stereo pair images
3. Run all cells sequentially
