---
layout: page
title: Long-Read Sequencing Methodology
title_zh: 长读长测序方法学
url_zh: /ch/projects/research_2_long_read_genomics/
description: Algorithms for transcript isoforms, structural variation, and regulatory disruption from PacBio and ONT long reads.
description_zh: 面向 PacBio 和 ONT 长读长数据的算法，用于解析转录本异构体、结构变异和调控扰动。
img: assets/img/projects/long_read_genomics.jpg
importance: 2
category: research
related_publications: true
---

We develop computational methods for **long-read RNA-seq and DNA-seq** that resolve complex transcript isoforms, fusion transcripts, structural variation, and regulatory disruption that are difficult to capture with short-read assays. Our methods span bulk and single-cell modalities and target both reference-based and assembly-based representations of the genome.

Lab-led contributions include **CTAT-LR-Fusion** for accurate fusion transcript identification at bulk or single-cell resolution {% cite Qin2025CTATLRFusion %}, somatic structural variant calling that combines pangenome and de novo personal genome assembly {% cite Qin2025LongReadSV %}, and **diploid donor-specific assemblies (DSAs)** as cancer reference genomes that recover over 20% additional somatic SVs missed on GRCh38 or CHM13 {% cite Zhang2025DSASV %}. Related publications in this space include colorSV, a long-range somatic SV caller that uses matched tumor-normal co-assembly graphs to recover translocations and other complex events {% cite Le2025colorSV %}; LongcallD, a local-haplotagging variant caller that jointly calls and phases small, structural, and low-fraction mosaic variants from PacBio HiFi and ONT reads {% cite Gao2026LongcallD %}; and FuFiHLA, a tool for full-field HLA allele typing directly from PacBio HiFi and ONT long reads {% cite Hu2026FuFiHLA %}. Together these tools improve sensitivity and precision for clinically relevant variation that short-read pipelines routinely miss.
