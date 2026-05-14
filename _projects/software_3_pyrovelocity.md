---
layout: page
title: Pyro-Velocity
description: Probabilistic RNA velocity inference from single-cell data with uncertainty quantification.
img: assets/img/projects/pyrovelocity.jpg
importance: 3
category: software
related_publications: true
github: https://github.com/pinellolab/pyrovelocity
---

**Pyro-Velocity** is a Bayesian probabilistic framework for RNA velocity inference in single-cell data {% cite Qin2022PyroVelocity %}. Built on top of Pyro and PyTorch, it models the dynamics of spliced and unspliced mRNA with full posterior uncertainty, enabling principled comparisons across cells, conditions, and developmental stages.

Unlike point-estimate velocity tools, Pyro-Velocity quantifies confidence in the inferred direction and magnitude of cell-state transitions, which is critical for downstream tasks such as fate mapping, lineage inference, and trajectory comparison in disease contexts. The model also integrates naturally with broader probabilistic single-cell pipelines and developmental-trajectory analyses {% cite Wang2021TrajectoryReview %}. Source code is available on [GitHub](https://github.com/pinellolab/pyrovelocity).
