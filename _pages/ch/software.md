---
layout: page
title: 开源软件
permalink: /ch/software/
lang: zh
translation_key: software
description: Qin AIM Lab 及合作者开发的软件和分析流程。
nav: true
nav_order: 5
---

我们的软件涵盖结构变异、长读长测序、空间分析和基因调控。点击卡片可查看项目介绍和相关论文。

<div class="software-list">
  {% assign software_projects = site.projects | where: "category", "software" | sort: "importance" %}
  {% for project in software_projects %}
    <article class="software-item">
      <div>
        <h2>{{ project.title_zh | default: project.title }}</h2>
        <p>{{ project.description_zh | default: project.description }}</p>
      </div>
      <nav aria-label="{{ project.title_zh | default: project.title }}链接">
        {% if project.github %}<a href="{{ project.github }}">GitHub</a>{% endif %}
        {% if project.redirect %}<a href="{{ project.redirect }}">网站</a>{% else %}<a href="{{ project.url_zh | default: project.url | relative_url }}">项目详情</a>{% endif %}
      </nav>
    </article>
  {% endfor %}
</div>

## 其他软件与分析流程

- [Pyro-Velocity](https://github.com/pinellolab/pyrovelocity)：建模 RNA 速率及单细胞状态预测的不确定性。
- [EchoSV](https://github.com/parklab/EchoSV)：跨参考基因组和单倍型比较、合并结构变异检测结果。
- [SpatialESS](https://github.com/qqinlab/SpatialESS)：分析空间细胞间通讯。
- [CellChatESS](https://github.com/qqinlab/CellChatESS)：支持空间细胞间通讯分析。
- [长读长 RNA-seq 分析流程](https://github.com/qqinlab/longread-rnaseq-pipeline)：处理长读长转录组数据。
- [ChiLin](https://github.com/cfce/chilin)：用于 ChIP-seq 和 DNase-seq 质控与分析。
