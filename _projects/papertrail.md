---
layout: page
title: PaperTrail
description: A decentralized web app for discovering and sharing research papers.
importance: 3
---

Team project for CSE 210: Principles of Software Engineering, UC San Diego. Oct 2026 – Dec 2026.

PaperTrail is a web app for discovering, saving and discussing research papers. It searches OpenAlex and stores user records on the AT Protocol, so people own their data.

{% include figure.liquid loading="eager" path="assets/img/papertrail.webp" class="img-fluid rounded z-depth-1" alt="PaperTrail search page with results for dynamic facial expression recognition" zoomable=true %}

My main contributions were:

- A community browser that finds papers published by other users across their personal data servers
- Sharing papers to Bluesky through OAuth
- Filtering papers by research area

We worked in Agile sprints with peer code review and automated checks in GitHub Actions.

**Built with** React, TypeScript, OpenAlex API and AT Protocol.

[View the code on GitHub](https://github.com/Caffeinated-Coders-CSE-210/PaperTrail)
