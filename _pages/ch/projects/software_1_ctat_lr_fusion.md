---
layout: page
title: CTAT-LR-Fusion
lang: zh
permalink: /ch/projects/software_1_ctat_lr_fusion/
description: 在 bulk 或单细胞分辨率下，基于长读长和短读长异构体测序进行准确的融合转录本识别。
related_publications: true
---

**CTAT-LR-Fusion** 是面向 PacBio 和 Oxford Nanopore isoform sequencing 的长读长融合转录本检测工具。它支持 bulk 和单细胞输入，可在有短读长证据时进行整合，并输出具有 isoform-level resolution 的高置信度融合结果 {% cite Qin2025CTATLRFusion %}。

该工具解决了复杂肿瘤转录组中短读长融合检测的长期限制，包括断点附近比对歧义、重复序列以及转录本异构体多样性等问题。它已整合到 Trinity Cancer Transcriptome Analysis Toolkit (CTAT) 中，适用于需要准确刻画融合转录本的癌症转录组研究。源码和文档见 [GitHub](https://github.com/TrinityCTAT/CTAT-LR-fusion)。
