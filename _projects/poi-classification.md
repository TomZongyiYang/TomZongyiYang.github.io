---
layout: page
title: Hierarchical classification of places
description: Predicting missing place categories from only a name and a location.
importance: 6
organization: Shandong University
period: Sep 2023 &ndash; Jun 2024
---

Course project with one teammate, supervised by Prof. Meng Chen, Shandong University. Sep 2023 – Jun 2024.

Many points of interest (POIs) in online maps have no category label, and the categories form a hierarchy. We built models that predict every level of the hierarchy from a place's name and location alone, without reviews or check-in data.

- **TBHC** combines TextCNN, which reads the place name, with BranchCNN, which predicts from coarse to fine categories.
- **ATBHC** adds attention and a graph convolutional network over nearby places.
- We compared TextCNN, TextRNN and TextRCNN as text encoders on two city districts.

#### Results

Accuracy of ATBHC at each level of the hierarchy:

| District        | Level 1 | Level 2 | Level 3 |
| :-------------- | ------: | ------: | ------: |
| Lixia, Jinan    |   88.6% |   67.1% |   65.2% |
| Haidian, Beijing |  88.5% |   74.1% |   68.1% |

In a separate comparison on the Lixia data, ATBHC reached 66.4% accuracy against 65.5% for STPA, the strongest baseline. STPA had the better mean reciprocal rank (0.783 against 0.769).
