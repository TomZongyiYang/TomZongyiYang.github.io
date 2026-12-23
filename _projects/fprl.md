---
layout: page
title: Facial expression recognition in real-world video
description: A video model guided by six facial regions. Published at ACM MMAsia 2026.
importance: 1
organization: Shandong University
period: Aug 2025 &ndash; Jun 2026
related_publications: false
---

Shandong University, advised by Prof. Lei Meng. Aug 2025 – Jun 2026.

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

#### Live demo

After the paper I built a small expression reader that runs in the browser. It is a separate and much lighter model, not FPRL itself, because FPRL relies on Grounded SAM 2 masks and does not run in real time.

{% include figure.liquid loading="lazy" path="assets/img/expression-demo.webp" class="img-fluid rounded z-depth-1" alt="The demo reading a sample clip, with the share of people who would pick each expression label" zoomable=true %}

- **Runs on the visitor's device.** About 15 readings a second on a laptop GPU, and no video is uploaded.
- **Predicts how people would disagree.** It is trained on the votes of about 10 raters per clip instead of a single label.
- **Adapts to a new face.** On 91 actors from CREMA-D, each scored by a model that had not seen them, a short neutral clip of the person raised accuracy from 58.5% to 63.3%. A single human rater, who did not see that clip, reached 56.6%.

[Open the demo](https://tomzongyiyang.github.io/facial-expression-reader/) or [view the code on GitHub](https://github.com/TomZongyiYang/facial-expression-reader)
