---
layout: page
title: Lisa
title_zh: Lisa
url_zh: /ch/projects/software_4_lisa/
description: Inferring transcriptional regulators through integrative modeling of public chromatin accessibility and ChIP-seq data.
description_zh: 通过整合建模公共染色质可及性和 ChIP-seq 数据，推断关键转录调控因子。
img: assets/img/projects/lisa.jpg
importance: 4
category: software
related_publications: true
github: https://github.com/liulab-dfci/lisa2
---

**Lisa** (epigenetic Landscape In Silico deletion Analysis) predicts the transcription factors most likely to regulate a user-supplied gene set by integrating tens of thousands of public ChIP-seq and chromatin accessibility datasets {% cite Qin2020Lisa %}. It models the chromatin landscape around each gene and uses in silico deletion of regulatory elements to score candidate regulators.

Lisa is widely used by experimental and computational groups to generate mechanistic hypotheses from differential expression results, screen hits, and disease-associated gene panels. It is part of the broader Cistrome ecosystem {% cite Mei2017CistromeDataBrowser %}, sharing its curated data foundation. Source code and a Python package are available on [GitHub](https://github.com/liulab-dfci/lisa2).
