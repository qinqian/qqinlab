---
layout: page
title: 长读长测序方法学
lang: zh
permalink: /ch/projects/research_2_long_read_genomics/
description: 面向 PacBio 和 ONT 长读长数据的算法，用于解析转录本异构体、结构变异和调控扰动。
related_publications: true
---

我们发展面向 **long-read RNA-seq and DNA-seq** 的计算方法，用于解析短读长技术难以捕获的复杂转录本异构体、融合转录本、结构变异和调控扰动。这些方法覆盖 bulk 和单细胞数据模式，同时关注基于参考基因组和基于组装的基因组表示。

课题组相关贡献包括 **CTAT-LR-Fusion**，用于在 bulk 或单细胞分辨率下准确识别融合转录本 {% cite Qin2025CTATLRFusion %}；结合 pangenome 和 de novo personal genome assembly 的体细胞结构变异检测方法 {% cite Qin2025LongReadSV %}；以及将 **diploid donor-specific assemblies (DSAs)** 作为癌症参考基因组，恢复 GRCh38 或 CHM13 上遗漏的 20% 以上体细胞 SV {% cite Zhang2025DSASV %}。相关工作还包括 colorSV {% cite Le2025colorSV %}、LongcallD {% cite Gao2026LongcallD %} 和 FuFiHLA {% cite Hu2026FuFiHLA %}。这些工具共同提升了对短读长流程常常遗漏的临床相关变异的检测灵敏度和精确度。
