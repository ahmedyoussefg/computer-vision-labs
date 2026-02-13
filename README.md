# Computer Vision  

A collection of hands-on labs from the **Computer Vision** course, covering classical image processing, geometry, and modern deep learning-based detection.

---

## Team Members

This repository was developed collaboratively by a team of **3 members**:

- [Ahmed Youssef](https://github.com/ahmedyoussefg)
- [Asser Ossama](https://github.com/asserelzeki6)
- [Mohamed Tarek](https://github.com/MohamedTarek26)

---

## Labs Overview

| # | Lab | Topics | Folder |
|:-:|-----|--------|--------|
| 1 | **Image Processing & Cartoonification** | Median/Bilateral filters, Laplacian edge detection, Hough Transform, lane detection | [`Lab01_Image_Processing_and_Cartoonification/`](Lab01_Image_Processing_and_Cartoonification/) |
| 2 | **Homography & Panorama Stitching** | SIFT features, homography estimation (LS, SVD, RANSAC), AR overlay, image stitching, inverse warping | [`Lab02_Homography_and_Panorama_Stitching/`](Lab02_Homography_and_Panorama_Stitching/) |
| 3 | **Stereo Vision** | Block matching (SAD/SSD), dynamic programming disparity, occlusion handling, integral images | [`Lab03_Stereo_Vision/`](Lab03_Stereo_Vision/) |
| 4 | **Object Detection** | Faster R-CNN, RT-DETR, YOLOv11, mAP evaluation, feature map visualization | [`Lab04_Object_Detection/`](Lab04_Object_Detection/) |

---

## Topics Covered

### Classical Computer Vision
- Image filtering (Median, Bilateral, Gaussian)
- Edge detection (Laplacian, Canny)
- Hough Transform (built-in & from scratch)
- Feature detection & matching (SIFT, KNN, Lowe's ratio test)
- Homography estimation (Least Squares, SVD/DLT, RANSAC)
- Image warping (inverse mapping, bilinear interpolation)
- Stereo vision (block matching, dynamic programming)

### Deep Learning for Vision
- Two-stage detectors (Faster R-CNN + FPN)
- Transformer-based detectors (RT-DETR)
- Single-stage detectors (YOLOv11)
- Transfer learning & evaluation (mAP@50, mAP@50:95)
- Feature map visualization

---

## Tech Stack

| Category | Tools |
|----------|-------|
| **Language** | Python 3 |
| **Environment** | Jupyter Notebook / Google Colab |
| **Core Libraries** | OpenCV, NumPy, Matplotlib, SciPy |
| **Deep Learning** | PyTorch, TorchVision, Ultralytics |
| **Evaluation** | TorchMetrics, pycocotools |
