---
layout: page
title: PaperTrail
description: A decentralized web app for discovering and sharing research papers.
importance: 3
organization: UC San Diego
period: Oct 2026 &ndash; Dec 2026
---

Team project for CSE 210: Principles of Software Engineering, UC San Diego. Oct 2026 – Dec 2026.

PaperTrail is a web app for discovering, saving and discussing research papers. It searches OpenAlex and stores user records on the AT Protocol, so people own their data.

{% include figure.liquid loading="eager" path="assets/img/papertrail.webp" class="img-fluid rounded z-depth-1" alt="PaperTrail search page with results for dynamic facial expression recognition" zoomable=true %}

My main contributions were:

- **Foundation.** Set up the frontend routes and shared TypeScript interfaces that let the team build features in parallel.
- **Community browser.** Finds and validates papers published by other users across their personal data servers, removes duplicates and recovers when some servers fail.
- **Bluesky sharing.** Posts papers through OAuth authorization and prevents duplicate posts.
- **Research area filter.** Covers 26 academic fields through the OpenAlex API.
- **Tests.** Service, component and end-to-end tests with Vitest and Playwright.

We worked in Agile sprints with peer code review and automated checks in GitHub Actions.

**Built with** React, TypeScript, OpenAlex API, AT Protocol, Vitest and Playwright.

[View the code on GitHub](https://github.com/Caffeinated-Coders-CSE-210/PaperTrail)
