---
layout: page
title: CTAT-LR-Fusion
title_zh: CTAT-LR-Fusion
url_zh: /ch/projects/software_1_ctat_lr_fusion/
description: Accurate fusion transcript identification from long- and short-read isoform sequencing at bulk or single-cell resolution.
description_zh: 在 bulk 或单细胞分辨率下，基于长读长和短读长异构体测序进行准确的融合转录本识别。
img: assets/img/projects/ctat_lr_fusion.jpg
importance: 1
category: software
related_publications: true
github: https://github.com/TrinityCTAT/CTAT-LR-fusion
---

**CTAT-LR-Fusion** is a long-read fusion transcript caller designed for PacBio and Oxford Nanopore isoform sequencing. It supports bulk and single-cell inputs, integrates short-read evidence when available, and produces high-confidence fusion calls with isoform-level resolution {% cite Qin2025CTATLRFusion %}.

The tool addresses long-standing limitations of short-read fusion detection in complex tumor transcriptomes, including ambiguous junctions, repetitive sequence at breakpoints, and isoform diversity. It is integrated with the Trinity Cancer Transcriptome Analysis Toolkit (CTAT) and used in cancer transcriptomics studies that require accurate fusion characterization. Source code and documentation are available on [GitHub](https://github.com/TrinityCTAT/CTAT-LR-fusion).
