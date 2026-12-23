---
layout: page
title: Choosing sites for new retail stores
description: Learning brand representations from where chains already have stores.
importance: 5
organization: Shandong University
period: Sep 2024 &ndash; Mar 2025
---

Shandong University, advised by Prof. Meng Chen. Sep 2024 – Mar 2025.

Where should a chain open its next store? This project treats a brand like a sentence and the city areas where it has stores like the words. Representations learned this way are used to recommend areas for new stores.

- Analyzed spatial patterns of retail chains using urban point-of-interest (POI) data.
- Built a two-stage representation pipeline: Word2Vec embeddings for city grid cells, then RNN/LSTM networks to model the sequence of cells for each brand.
- Designed a multi-task model that combines contrastive learning, with attention to fuse grid sequences into one brand representation, and an auxiliary task that predicts whether a grid cell belongs to a brand.

**Built with** PyTorch.
