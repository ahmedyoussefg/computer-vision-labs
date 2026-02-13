# Lab 01 — Image Processing & Cartoonification

## Overview

This lab explores classical image processing techniques through two real-world applications: **image cartoonification** and **road lane detection using the Hough Transform**.

---

## Contents

| File | Description |
|------|-------------|
| `CV_Lab1.ipynb` | Complete notebook with code, explanations, and results |

---

## Part 1: Image Cartoonification

Transform real photographs into cartoon-style images using a pipeline of classical filters.

### Pipeline

```
Input Image
    │
    ├──► Grayscale Conversion
    │        │
    │        ├──► Median Filter (noise reduction)
    │        │        │
    │        │        └──► Laplacian Edge Detection
    │        │                 │
    │        │                 └──► Binary Thresholding ──► B&W Sketch
    │
    └──► Bilateral Filter (color smoothing) ──► "Painting" Effect
                                                     │
                                                     └──► Overlay with Sketch ──► Final Cartoon
```

### Key Techniques
- **Grayscale conversion** — reduce complexity to single channel
- **Median filtering** — remove salt-and-pepper noise while preserving edges
- **Laplacian filter** — second-derivative edge detection
- **Binary thresholding** — create clean black-and-white edge masks
- **Bilateral filter** — smooth colors while keeping edges sharp (painting effect)
- **Image overlay** — combine edge sketch with painted image for cartoon effect

### Dataset
Images sourced from the [Berkeley Segmentation Dataset (BSDS)](https://www2.eecs.berkeley.edu/Research/Projects/CS/vision/bsds/).

---

## 🧪 Part 2: Road Lane Detection Using Hough Transform

Detect lane markings on road images using edge detection and the Hough Transform.

### Pipeline

```
Input Road Image
    │
    ├──► Gaussian Smoothing
    │
    ├──► Canny / Laplacian Edge Detection
    │
    ├──► Region of Interest (ROI) Masking
    │
    └──► Hough Transform (Line Detection)
              │
              ├──► Built-in (cv2.HoughLines)
              │
              └──► Manual Implementation from Scratch
                        │
                        ├──► Accumulator Space Visualization (ρ–θ)
                        ├──► Peak Detection with Non-Maximum Suppression
                        ├──► Angle-based Filtering
                        └──► Line Refinement (merge nearby lines)
```

### Key Techniques
- **Canny edge detection** — robust gradient-based edge finder
- **ROI masking** — focus processing on the road region
- **Hough Transform (built-in)** — OpenCV's `cv2.HoughLines` for fast detection
- **Hough Transform (manual)** — full from-scratch implementation including:
  - Accumulator array construction
  - Non-Maximum Suppression (NMS) for peak detection
  - Angle filtering and line refinement/merging

---

## 🛠️ Dependencies

```
opencv-python
numpy
matplotlib
scipy
```

## 🚀 How to Run

1. Open `CV_Lab1.ipynb` in Jupyter Notebook or Google Colab
2. Update the image paths to point to your local/drive images
3. Run all cells sequentially
