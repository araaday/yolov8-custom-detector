<div align="center">

<h1>🎯 yolov8-custom-detector</h1>

<p><strong>Lightweight YOLOv8n custom object detection pipeline trained with Ultralytics &amp; PyTorch CUDA for Brainhack.</strong></p>

<p>
  <img src="https://img.shields.io/badge/YOLOv8-Ultralytics-00FFFF?style=flat-square" alt="YOLOv8" />
  <img src="https://img.shields.io/badge/PyTorch-CUDA-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Notebook-Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter" />
</p>

</div>

---

## Overview

End-to-end custom object detection workflow built on **YOLOv8 Nano (`yolov8n.pt`)** for fast GPU training and real-time single-class inference (`0: plushie`), originally developed for **Brainhack**.

## Highlights

- **Edge-Friendly Backbone** — Fine-tunes `yolov8n.pt` at `640×640` resolution for low-latency inference on laptop GPUs (trained on RTX 3060 CUDA).
- **Structured Dataset Config** — Uses standard YOLO format annotations (`labels/`) wired through `detect.yaml`.
- **Reproducible Notebook** — Full training, validation, and prediction workflow documented in `yolo.ipynb`.

## Quick Start

```bash
pip install ultralytics torch
```

Update the dataset `path` in `detect.yaml` to point to your local dataset directory, then run training via CLI or `yolo.ipynb`:

```bash
yolo detect train model=yolov8n.pt data=detect.yaml imgsz=640 batch=16 epochs=50
```
