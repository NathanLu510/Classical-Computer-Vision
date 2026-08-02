# Classical Computer Vision

A computer vision coursework project exploring two fundamental computer vision tasks using classical image processing and feature extraction techniques:

* **Feature-based image matching**
* **Coin detection using a custom Circular Hough Transform**

The project is implemented as a single Jupyter Notebook and demonstrates both qualitative and quantitative evaluation of traditional computer vision algorithms.

---

## Overview

This project investigates two classical computer vision problems.

### 1. Feature-Based Image Matching

A complete feature matching pipeline is implemented to identify corresponding points between two images.

The pipeline consists of:

* FAST keypoint detection
* SIFT feature descriptor extraction
* FLANN nearest-neighbour matching
* Lowe's ratio test for filtering ambiguous matches
* RANSAC for evaluating match reliability

The notebook visualises detected keypoints, feature correspondences, and evaluates matching quality through quantitative metrics.

### 2. Coin Detection

The second task develops a custom coin counting system using the Circular Hough Transform.

The processing pipeline includes:

* Image preprocessing
* Edge detection
* Circular Hough Transform voting
* Circle detection
* Coin counting

The implementation explores the challenges of detecting coins under varying lighting conditions, image noise, overlapping objects, and different coin sizes.

---

## Features

* FAST feature detection
* SIFT feature descriptors
* FLANN feature matching
* Lowe's ratio test
* RANSAC-based match evaluation
* Custom Circular Hough Transform implementation
* Image preprocessing
* Edge detection
* Coin detection and counting
* Quantitative performance evaluation
* Visualisation of intermediate processing stages

---

## Repository Structure

```text
.
├── scc322cw.ipynb
├── NotreDame1.png
├── NotreDame2.png
├── Infolab1.png
├── Infolab2.png
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Technologies

* Python
* OpenCV
* NumPy
* SciPy
* Pandas
* Matplotlib
* Jupyter Notebook

---

## Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

---

## Running the Project

Open the notebook using Jupyter Notebook, JupyterLab, or Visual Studio Code:

```bash
jupyter notebook scc322cw.ipynb
```

The notebook expects the accompanying image files (`NotreDame1.png`, `NotreDame2.png`, `Infolab1.png`, and `Infolab2.png`) to be located in the project directory.

---

## Results

The notebook includes:

* Visualisations of detected feature points
* Raw and filtered feature matches
* RANSAC inlier analysis
* Matching quality evaluation
* Coin detection visualisations
* Coin counting results

These experiments demonstrate the effectiveness of classical computer vision techniques for image matching and object detection without relying on deep learning models.

---

## Learning Outcomes

This project demonstrates practical implementation of:

* Local feature detection and description
* Feature matching and geometric verification
* Robust model estimation using RANSAC
* Image preprocessing techniques
* Circular Hough Transform implementation
* Quantitative evaluation of computer vision algorithms

---

## Author

Nathan Lu
