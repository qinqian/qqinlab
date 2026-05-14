---
layout: page
title: Lisa
description: Inferring transcriptional regulators through integrative modeling of public chromatin accessibility and ChIP-seq data.
img: assets/img/projects/lisa.jpg
importance: 4
category: software
related_publications: true
github: https://github.com/liulab-dfci/lisa2
---

**Lisa** (epigenetic Landscape In Silico deletion Analysis) predicts the transcription factors most likely to regulate a user-supplied gene set by integrating tens of thousands of public ChIP-seq and chromatin accessibility datasets {% cite Qin2020Lisa %}. It models the chromatin landscape around each gene and uses in silico deletion of regulatory elements to score candidate regulators.

Lisa is widely used by experimental and computational groups to generate mechanistic hypotheses from differential expression results, screen hits, and disease-associated gene panels. It is part of the broader Cistrome ecosystem {% cite Mei2017CistromeDataBrowser %}, sharing its curated data foundation. Source code and a Python package are available on [GitHub](https://github.com/liulab-dfci/lisa2).
