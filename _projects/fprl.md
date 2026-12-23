---
layout: page
title: Facial expression recognition in real-world video
description: A video model guided by six facial regions. Published at ACM MMAsia 2026.
importance: 1
organization: Shandong University
period: Aug 2025 &ndash; Jun 2026
related_publications: false
---

This page covers two separate pieces of work: a [published paper](#paper) and a [browser demo](#demo) inspired by its idea.

---

### 1. Paper: Facial Primitive-guided Representation Learning (FPRL) {#paper}

*Shandong University, advised by Prof. Lei Meng. Aug 2025 – Jun 2026. Published at ACM MMAsia 2026.*

Video models that look at the whole frame pick up background, lighting and head pose along with the expression. I led the development of Facial Primitive-guided Representation Learning (FPRL), which points the model at the parts of the face that carry emotion. My work covered model design, training, benchmarking, ablation studies and visualization.

#### How it works

1. **Encode.** Grounded SAM 2 segments six facial regions (two eyes, two cheeks, nose and mouth), and each region becomes its own token.
2. **Model motion.** Frame-to-frame changes in those tokens capture how each region moves.
3. **Inject.** The region tokens are fused back into the global video representation before classification.

#### Results

Improvement over the video-only S4D baseline, in percentage points:

| Dataset | Unweighted average recall | Weighted average recall |
| :------ | ------------------------: | ----------------------: |
| MAFW    |                     +1.51 |                   +1.06 |
| DFEW    |                     +0.15 |                   +0.34 |

I tested the design with module ablations, alternative ways of modeling motion, different injection depths and Grad-CAM visualizations. They support the contribution of each module.

[Read the paper](https://doi.org/10.1145/3862739.3863276)

---

### 2. Demo: Facial expression reader {#demo}

*Personal project. Dec 2026.*

A web app that reads expressions from a camera in real time. It takes up the paper's idea of reading local facial movement over time, but it is a new, much smaller model and **does not use the FPRL method**. The results above do not apply to it.

[Open the demo](https://tomzongyiyang.github.io/facial-expression-reader/) or [view the code and evaluation on GitHub](https://github.com/TomZongyiYang/facial-expression-reader)

{% include figure.liquid loading="lazy" path="assets/img/expression-demo.webp" class="img-fluid rounded z-depth-1" alt="The demo reading a video clip, with the share of people who would pick each expression label" zoomable=true %}

|                 | Paper (FPRL)                                       | Demo                                                 |
| :-------------- | :------------------------------------------------- | :--------------------------------------------------- |
| **Goal**        | Higher accuracy on real-world video                | Real-time use in a browser                           |
| **Local cues**  | Six regions segmented by Grounded SAM 2            | 52 facial movement scores from MediaPipe             |
| **Output**      | One expression label per clip                      | How a group of people would divide between six labels |
| **Data**        | MAFW and DFEW                                      | CREMA-D                                              |

#### Features

- **Private.** Video is processed on the visitor's device and never uploaded.
- **Real time.** It gives about 15 readings a second on a laptop GPU.
- **Adapts to the user.** A short calibration on a neutral face makes readings more accurate.

#### Results

Accuracy on 91 CREMA-D actors, each scored by a model that had not seen them:

| Method                | Accuracy |
| :-------------------- | -------: |
| Demo, calibrated      |    63.3% |
| Demo, not calibrated  |    58.5% |
| One human rater       |    56.6% |

The human raters did not see a neutral reference, so the uncalibrated result is the fair comparison.
