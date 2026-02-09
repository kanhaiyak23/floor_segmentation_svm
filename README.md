# Floor vs. Non-Floor Segmentation Project

## Overview

This project implements and compares three distinct approaches for segmenting floor areas in indoor scenes using computer vision and machine learning techniques. The goal is to accurately identify drivable/walkable floor surfaces, which is a critical task for autonomous navigation and robotics.

## Methodology

We explore three segmentation strategies, ranging from simple pixel-wise classification to more advanced region-based methods:

### 1. Pixel-based RGB Classification
- **Concept**: Treats each pixel independently based solely on its color information.
- **Features**: Red, Green, Blue (RGB) intensity values.
- **Model**: Support Vector Machine (SVM) with RBF kernel.
- **Pros**: Fast and simple.
- **Cons**: Sensitive to lighting changes; fails when floor and objects share similar colors.

### 2. Pixel-based RGB + Spatial Classification
- **Concept**: Incorporates spatial location priors, leveraging the fact that floors typically occupy the lower portion of images.
- **Features**: RGB values + Normalized (x, y) coordinates.
- **Model**: SVM with RBF kernel.
- **Pros**: Improves robustness by learning spatial context.
- **Cons**: May overfit to specific camera viewpoints or angles.

### 3. Region-based Classification (SLIC + SVM)
- **Concept**: Segments the image into perceptually meaningful "superpixels" before classification.
- **Technique**: Simple Linear Iterative Clustering (SLIC).
- **Features**: Region mean color, standard deviation, centroid position, and size.
- **Model**: SVM trained on region-level features.
- **Pros**: Produces spatially coherent segments with smooth boundaries; highly robust to noise.
- **Cons**: Computationally more intensive due to superpixel generation.

## Dataset

- **Training Set**: 8 high-resolution images with precise polygon annotations in COCO format.
- **Testing Set**: 2 images for qualitative evaluation.
- **Classes**: `Floor` (1) vs. `Non-Floor` (0).

## Installation

1. **Clone the repository**:
   ```bash
   git clone <repository_url>
   cd floor_vs_nonfloor_project
   ```

2. **Create a virtual environment** (Recommended):
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. **Install dependencies**:
   ```bash
   pip install opencv-python scikit-learn scikit-image numpy matplotlib jupyter
   ```

## Usage

1. **Launch Jupyter Notebook**:
   ```bash
   jupyter notebook floor_segmentation.ipynb
   ```

2. **Run Analysis**:
   - Open `floor_segmentation.ipynb`.
   - Run all cells sequentially to:
     - Load and preprocess the dataset.
     - Extract features for all three approaches.
     - Train the SVM models.
     - Evaluate performance metrics (Accuracy, Precision, Recall).
     - Visualize segmentation masks and comparison charts.

## Results & Performance

The notebook generates a detailed comparison of the three methods. General observations:

- **Accuracy**: Region-based > RGB+Spatial > RGB-only.
- **Visual Quality**: Region-based methods produce the cleanest, most usable masks with smooth boundaries.
- **Speed**: Pixel-based methods are faster significantly faster to train, but region-based offers a better trade-off for quality.

## Project Structure

```
├── dataset/
│   ├── training_set/
│   │   ├── labels.json    # COCO-format annotations
│   │   └── ...            # Training images
│   └── testing_set/
├── floor_segmentation.ipynb   # Main analysis notebook
├── verify_project.py          # Script to verify setup
└── README.md                  # Project documentation
```

## License

This project is for educational purposes as part of the Floor vs. Non-Floor Segmentation assignment.
