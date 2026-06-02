---
layout: page
title: minisv
title_zh: minisv
url_zh: /ch/projects/software_2_long_read_sv/
description: Improving long-read somatic structural variant calling with pangenome and de novo personal genome assembly.
description_zh: 结合泛基因组和从头个人基因组组装，提高长读长体细胞结构变异检测的灵敏度与精确度。
img: assets/img/projects/long_read_sv.jpg
importance: 2
category: software
related_publications: true
github: https://github.com/qinqian/minisv.py
---

This project develops a long-read somatic structural variant (SV) calling framework that leverages **pangenome graphs** and **de novo personal genome assembly** to improve sensitivity and precision over reference-only pipelines {% cite Qin2025LongReadSV %}.

Tumor genomes harbor SVs in repetitive, hypervariable, and low-mappability regions where reference-based callers systematically lose recall. By assembling each individual's genome and comparing tumor and matched-normal reads against pangenome-aware coordinates, the method recovers complex somatic events including large indels, mobile element insertions, and tandem duplications. Source code is available on [GitHub](https://github.com/qinqian/minisv.py). Related publications include colorSV for long-range somatic SV calling from co-assembly graphs {% cite Le2025colorSV %} and LongcallD for joint calling and phasing of small, structural, and mosaic variants from long reads {% cite Gao2026LongcallD %}.
