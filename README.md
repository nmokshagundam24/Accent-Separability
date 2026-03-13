# Accent Separability

Analyzing and probing **style embeddings** in TTS models for accent and speaker separability. This repository contains experiments across multiple datasets — IVIE, SPICOR, IndicTIMIT, and ESD — examining how well speech model representations capture accent identity, speaker identity, sentence type, and emotion.

---

## Overview

This project investigates whether latent representations from StyleTTS2 encode linguistically meaningful structure such as:

- **Accent identity** (e.g., different regional or L2 accents of English)
- **Speaker identity** within and across accents
- **Sentence type** (e.g., declarative vs. interrogative)
- **Emotion** (using the ESD emotional speech dataset)

Embeddings are visualized and evaluated using **PCA** and **t-SNE**, and clustering quality is assessed with standard metrics.

---

## Repository Structure

```
Accent-Separability/
├── Accent similarity.ipynb              # Pairwise accent similarity analysis
├── Clustering_ESD_Emotion.ipynb         # Clustering by emotion (ESD dataset)
├── Clustering_IVIE_accent.ipynb         # Clustering by accent (IVIE dataset)
├── Clustering_IVIE_sentencetype.ipynb   # Clustering by sentence type (IVIE)
├── Clustering_IVIE_speakertype.ipynb    # Clustering by speaker type (IVIE)
├── Clustering_SPICOR_accent.ipynb       # Clustering by accent (SPICOR dataset)
├── IndicTIMIT_Analysis.ipynb            # Analysis on IndicTIMIT (Indian English accents)
└── four_models_comparison.ipynb         # Comparison across four speech models
```

---

## Datasets

| Dataset | Description |
|---|---|
| **IVIE** | Multi-accent British English corpus with diverse regional varieties |
| **SPICOR** | IISc Speech corpus for TTS evaluation |
| **IndicTIMIT** | TIMIT-style corpus of Indian English speakers across regional accents |
| **ESD** | Emotional Speech Dataset for emotion-conditioned analysis |

---

## Methods

- **Embedding extraction** from pre-trained speech models (style encoder representations)
- **Dimensionality reduction** via PCA and t-SNE for visualization
- **Clustering analysis** to measure separability of accent, speaker, sentence type, and emotion
- **Model comparison** across four speech model architectures

---

## Related Work

This work is part of the research behind:

> **Style-Probe: Analyzing and Adapting Style Embeddings for Native-to-Indian English Accent Transfer**
> Namrata Mokshagundam, Chiranjeevi Yarra
> *Under Review (Interspeech 2026)*

---

## Author

**Namrata Mokshagundam**
IIIT Hyderabad — Speech Processing Lab
