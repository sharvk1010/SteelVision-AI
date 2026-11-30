# STEELVISION AI
**Explainable Computer-Vision Framework for Real-Time Detection and Localisation of Steel Surface Defects**

> Built by **Team VELTRIX** (MIT CSN, Chhatrapati Sambhajinagar) for **VYOM 2026–27** — Software Track, Domain 3 (*AI, ML & Computational Intelligence*).

---

## Overview
**STEELVISION AI** is a lightweight, explainable decision-support web application designed to help quality-control teams and small-to-medium steel manufacturers screen surface defects consistently without expensive industrial GPU hardware.

### Key Capabilities
- **Low-Contrast Preprocessing:** Applies OpenCV **CLAHE** (Contrast Limited Adaptive Histogram Equalization) to normalize uneven factory lighting before inference.
- **Multi-Class Defect Detection & Localisation:** Fine-tuned **YOLOv8n / YOLOv11n** detector trained on the **NEU-DET** benchmark (1,800 images across 6 classes: *crazing, inclusion, patches, pitted surface, rolled-in scale,* and *scratches*).
- **Explainable Visual Overlays:** Generates **Eigen-CAM / Grad-CAM** attention heatmaps alongside bounding boxes so inspectors can verify *why* a region was flagged.
- **Human-in-the-Loop Confidence Triage:** Automatically flags uncertain detections (`35%–65%` confidence) for mandatory operator review and logs every inspection in **SQLite**.

---

## Tech Stack
- **Model & Vision:** Python, PyTorch, Ultralytics YOLO (`v8n`/`v11n`), OpenCV (`CLAHE`), `pytorch-grad-cam`
- **Backend & Storage:** FastAPI, Uvicorn, SQLite
- **Frontend:** HTML5, CSS3, Vanilla JavaScript

---

## Quick Start
```bash
git clone https://github.com<your-username>/SteelVision-AI.git
cd SteelVision-AI
pip install -r requirements.txt
uvicorn backend.app:app --reload
```

---

## Evaluation Metrics (NEU-DET Held-Out Test Split)

| Metric | Target | Measured (Test Set) |
| :--- | :--- | :--- |
| mAP@0.5 | ≥ 0.70 | *To be updated post-training* |
| Precision / Recall | Balanced | *To be updated post-training* |
| CPU Inference Latency | < 50 ms / image | *To be updated post-training* |

---

## Team VELTRIX — MIT CSN, Chhatrapati Sambhajinagar
1. **Sharv Kulkarni** *(Team Leader)* — System Architecture, FastAPI Backend & Deployment
2. **Shaurya Deshmukh** — NEU-DET Dataset Prep & YOLOv8n/v11n Model Training
3. **Omkar Shinde** — OpenCV CLAHE Preprocessing & Eigen-CAM / Grad-CAM Explainability
4. **Vaibhav Shirbhate** — Inspector Workbench Frontend (HTML/CSS/JS) & Overlay UI
5. **Sarthak Alanjkar** — SQLite Audit History, Confidence Triage Logic & Pitch/Testing
# SteelVision-AI
