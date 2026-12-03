---
title: Interpretable Differentially Private Continual Learning with Prototype-Based Classifiers
description: "A differentially private prototype-based continual learning framework built on pretrained backbones, combining memory-free learning with inherently interpretable nearest-prototype classification."
status: preprint
authors: [Yuan He, Talal Alrawajfeh, Wachirapatra Mahatubgris, Agil Aghasanli, Mikko A. Heikkilä, Plamen Angelov, Antti Honkela]
venue: arXiv preprint
year: 2026
paperUrl: https://arxiv.org/pdf/2612.01358
arxivUrl: https://arxiv.org/abs/2612.01358
tags: [Differential privacy, Continual learning, Interpretability]
featured: true
order: 2
---

Continual learning under differential privacy involves competing objectives: learning from new tasks without catastrophic forgetting while preserving privacy. Requiring model decisions to be interpretable adds a further trade-off, particularly when no sensitive state such as memory buffers can be retained across tasks.

We introduce a differentially private prototype-based continual learning framework built on pretrained backbones, where each class is represented by a single differentially private prototype and predictions are made by nearest-prototype classification in a shared embedding space. This removes the need to store samples while making the decision rule inherently interpretable, with novel DP-friendly loss functions controlling continual learning trade-offs.

On the Split-CIFAR-100 and Split-ImageNet-R benchmarks, the method achieves similar or higher accuracy than a state-of-the-art interpretable DP continual learning baseline while remaining competitive with a stronger non-interpretable DP baseline across challenging settings. We also introduce two complementary ways to interpret the learned DP prototypes using either publicly available pretraining data or synthetic samples from a generative model.

Shared as an [arXiv preprint](https://arxiv.org/abs/2612.01358) on 1 December 2026.
