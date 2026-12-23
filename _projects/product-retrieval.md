---
layout: page
title: Product retrieval for live-stream video
description: Matching products to live-stream video by combining image and text features.
importance: 4
---

Shandong University, supervised by Prof. Lei Meng. Sep 2024 – Feb 2025.

A multimodal retrieval system that matches products to live-stream video, built in PyTorch on 50K video-product pairs. It combines Faster R-CNN for visual features, a GRU for temporal text modeling and BPR-MF for product ranking.

Results on 15K test queries:

| Fusion method         |   AUC |
| :-------------------- | ----: |
| Attention-based       | 0.893 |
| Feature concatenation | 0.871 |
