<div align="center">

# WasteNet — Environmental Waste Classification

### Deep learning waste classification and recycling assistance system achieving 95.15% accuracy across 6 waste categories using Vision Transformers

[![Python](https://img.shields.io/badge/Python-3.10%2B-22D3EE?style=for-the-badge&logo=python&logoColor=F4F7FF&labelColor=060B16)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-3B82F6?style=for-the-badge&logo=pytorch&logoColor=F4F7FF&labelColor=060B16)](https://pytorch.org/)
[![Accuracy](https://img.shields.io/badge/Best%20Accuracy-95.15%25-10B981?style=for-the-badge&labelColor=060B16)](#model-benchmarks)
[![Flask](https://img.shields.io/badge/Flask-Backend%20API-8B5CF6?style=for-the-badge&logo=flask&logoColor=F4F7FF&labelColor=060B16)](https://flask.palletsprojects.com/)

[Overview](#overview) · [Features](#features) · [Model Benchmarks](#model-benchmarks) · [Architecture](#architecture) · [Getting Started](#getting-started) · [Tech Stack](#tech-stack)

</div>

---

## Overview

**WasteNet** is a university Deep Learning & Computer Vision project tackling real-world waste sorting and recycling assistance. It progressively trains and benchmarks **5 neural network architectures**—from a custom CNN baseline to transfer learning and Vision Transformers—classifying waste images into **6 recyclable categories**:

- **Plastic** · **Paper** · **Metal** · **Glass** · **Organic Waste** · **E-Waste**

---

## Features

- **5-Architecture Study**: End-to-end experiments spanning data collection, preprocessing, baseline CNN, improved CNN, transfer learning, Vision Transformer, hybrid ablation, and final analysis report.
- **Interactive Web Dashboard**: Upload waste images or run real-time camera detection with confidence score visualization and recycling guidance.
- **Model Comparison**: Quantitative accuracy and F1-score comparison across all trained architectures.

---

## Model Benchmarks

| Model | Accuracy | F1 Score | Strategy |
| :--- | :---: | :---: | :--- |
| **ViT-Small (Best)** | **95.15%** | **0.9516** | Vision Transformer (`timm`) |
| **EfficientNet-B0** | 94.42% | — | Transfer Learning |
| **Improved CNN** | 61.65% | — | BatchNorm + Residual Blocks |
| **Baseline CNN** | 50.24% | — | Built from scratch |
| **Hybrid CNN-Attention** | 40.53% | — | ResNet50 + CBAM |

---

## Architecture

```text
Environmental-Waste-Classification/
├── 01_data_collection.ipynb     # Dataset gathering & inspection
├── 02_preprocessing.ipynb       # Cleaning, resizing & augmentation
├── 03_baseline_cnn.ipynb        # Custom CNN baseline
├── 04_improved_cnn.ipynb        # Residual blocks + BatchNorm
├── 05_transfer_learning.ipynb   # EfficientNet-B0 transfer learning
├── 06_vit.ipynb                 # Vision Transformer (ViT-Small, 95.15%)
├── 07_hybrid_ablation.ipynb     # ResNet50 + CBAM ablation study
├── 08_analysis_report.ipynb     # Final comparative analysis report
├── data/                        # Dataset assets
└── wastenet_project/
    ├── app.py                   # Flask inference backend
    └── waste_nn_dashboard.html  # Interactive web dashboard
```

---

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Deep Learning** | PyTorch + `timm` | Model training, transfer learning & ViT |
| **Image Processing** | OpenCV | Preprocessing & camera capture |
| **Backend API** | Flask | Serving real-time predictions |
| **Frontend** | HTML / CSS / JavaScript | Interactive classification dashboard |
| **Experimentation** | Jupyter Notebooks | Reproducible 8-stage pipeline |

---

## Getting Started

```bash
# Clone repository
git clone https://github.com/martinwassimx/Environmental-Waste-Classification.git
cd Environmental-Waste-Classification

# Run the Flask inference backend
cd wastenet_project
python app.py
```

In a second terminal inside `wastenet_project/`, serve the dashboard:

```bash
python -m http.server 8080
```

Open [http://127.0.0.1:8080/waste_nn_dashboard.html](http://127.0.0.1:8080/waste_nn_dashboard.html) in your browser.

---

## License

Academic Deep Learning Project. All Rights Reserved © 2026 **Martin Wassim**.

---

<div align="center">

**[Portfolio](https://www.martinx.work/) · [GitHub](https://github.com/martinwassimx) · [LinkedIn](https://www.linkedin.com/in/martin-wassim/) · [Systemize EG](https://www.systemize-eg.tech/) · [Email](mailto:martinwassims@gmail.com)**

<sub>Built & maintained by <b>Martin Wassim</b> · © 2026</sub>

</div>
