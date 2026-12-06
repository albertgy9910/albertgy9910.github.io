---
layout: about
title: about
permalink: /
subtitle: Ph.D. Student in Computer Science, UC Riverside
pronunciation: Pronounced "Guh-yahng Shoo" — feel free to call me Albert.

profile:
  align: right
  image: albert.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Computer Science and Engineering</p>
    <p>University of California, Riverside</p>
    <p><a href="mailto:gxu048@ucr.edu">gxu048@ucr.edu</a></p>

news: true # includes a list of news items
selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page
---

I am **Geyang (Albert) Xu**, a Ph.D. student in Computer Science at the [University of California, Riverside](https://www.cs.ucr.edu/), advised by [Prof. Qian Zhang](https://www.cs.ucr.edu/~qzhang/) in the RIPLE group.

My research is at the intersection of **software engineering** and **AI**. I study how LLM coding agents evolve, maintain, and coordinate changes to existing software—when repository precedent conflicts with new task intent, and when findings from sub-agents never reach the main agent. The goal is to make long-horizon, agentic software engineering more reliable: agents should preserve existing functionality, follow the intended design, and keep the resulting code maintainable as repositories change.

I also work on testing deep-learning compilers. With collaborators I build agentic semantic oracles ([Propilot](https://arxiv.org/abs/2606.06747)) and cross-layer constraint checks ([XCheck](https://arxiv.org/abs/2606.18421)) that find silent miscompilations and compiler–platform interaction bugs in systems such as TVM, ONNX-MLIR, and GeneSys.

I received an M.S. in Computer Science from **UC San Diego** and a B.S. from the **University of Liverpool**. At UCSD I worked with [Prof. Babak Salimi](https://bsalimi.github.io/) on stress-testing machine learning pipelines under adversarial data corruption, published in **PVLDB / VLDB 2026**.

<div style="clear: both;"></div>

### Research Interests

- **Long-horizon agentic software engineering**: how coding agents evolve existing repositories, and when they follow repository precedent versus new task intent
- **Multi-agent coding systems**: whether sub-agent findings are delivered to the main agent, and how orchestration changes task outcomes
- **Testing deep-learning compilers**: semantic oracles and cross-layer constraints for reliable compiler and platform behavior
- **Software engineering for machine learning**: robustness and reliability of ML pipelines and data workflows
