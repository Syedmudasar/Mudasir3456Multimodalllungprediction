<h1 align="center">🫁 Multimodal Lung Disease Prediction</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/Domain-Healthcare%20AI-2E9EF7?style=flat-square" />
  <img src="https://img.shields.io/badge/Status-Active%20Research-success?style=flat-square" />
</p>

> Deep multimodal learning for lung disease prediction: medical imaging combined with clinical patient data in a single model.

## 📖 Overview

A single modality rarely tells the whole clinical story. This project studies how **imaging features** (e.g. chest CT / X-ray) and **clinical features** (demographics, symptoms, lab results, history) can be fused to make lung disease prediction more accurate and more robust.

## 🏗️ Approach

```
 Medical Image ──► CNN / ViT encoder ──┐
                                        ├──► Fusion module ──► Classifier ──► Prediction
 Clinical Data ──► MLP / Tabular enc. ─┘   (concat / attention)
```

- **Image branch:** pretrained CNN / Vision Transformer backbone
- **Clinical branch:** feed-forward encoder for tabular features
- **Fusion:** early, late, and attention-based strategies compared
- **Explainability:** Grad-CAM for imaging, SHAP for clinical features

## 📂 Repository Structure

```
├── data/            # data loaders & preprocessing (no patient data committed)
├── models/          # image, clinical, and fusion networks
├── notebooks/       # experiments & visualizations
├── train.py
├── evaluate.py
└── requirements.txt
```

## 🚀 Getting Started

```bash
git clone https://github.com/Syedmudasar/Mudasir3456Multimodalllungprediction.git
cd Mudasir3456Multimodalllungprediction
pip install -r requirements.txt
python train.py
```

## 📊 Results

_Results will be added after publication._

| Model | Modality | Accuracy | AUC |
|---|---|---|---|
| Image-only baseline | Imaging | – | – |
| Clinical-only baseline | Tabular | – | – |
| **Multimodal fusion** | Both | – | – |

## 📄 Citation

If you find this work useful, please cite (to be updated):

```bibtex
@article{syed2026multimodal,
  title  = {Multimodal Deep Learning for Lung Disease Prediction},
  author = {Syed, Mudasir and others},
  year   = {2026}
}
```

## 👤 Author

**Mudasir Syed**, Research Scholar, NIT Srinagar · [GitHub](https://github.com/Syedmudasar)
