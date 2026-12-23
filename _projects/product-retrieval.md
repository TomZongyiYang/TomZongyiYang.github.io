---
layout: page
title: Product retrieval for live-stream video
description: Matching products to live-stream video by combining image and text features.
importance: 4
organization: Shandong University
period: Sep 2024 &ndash; Feb 2025
---

Shandong University, supervised by Prof. Lei Meng. Sep 2024 – Feb 2025.

A multimodal retrieval system that finds the product a live-stream host is talking about, built in PyTorch on 50K video-product pairs. It combines Faster R-CNN for visual features, a GRU for temporal text modeling and BPR-MF for product ranking.

- Precomputing features offline made training 100 times faster per sample.
- Refined negative sampling to handle class imbalance across 23 product categories.

Results on 15K test queries:

| Fusion method         |   AUC |
| :-------------------- | ----: |
| Attention-based       | 0.893 |
| Feature concatenation | 0.871 |
