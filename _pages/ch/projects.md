---
layout: page
title: 研究项目
permalink: /ch/projects/
lang: zh
translation_key: projects
description: Qin AIM Lab 的研究方向与开源软件。
nav: true
nav_order: 4
display_categories: [research, software]
horizontal: false
---

**Qin AIM Lab** 面向 AI 与多组学交叉领域发展计算方法，重点关注空间转录组学、RNA velocity 与细胞命运预测、长读长测序、癌症与临床基因组学以及调控基因组学。以下展示课题组的主要**研究方向**和正在开发维护的**开源软件**。每张卡片链接到简要介绍和相关论文。

<!-- pages/projects.md -->
<div class="projects">
{% if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {% for category in page.display_categories %}
  {% if category == "research" %}
    {% assign category_label = "研究方向" %}
  {% elsif category == "software" %}
    {% assign category_label = "开源软件" %}
  {% else %}
    {% assign category_label = category %}
  {% endif %}
  <a id="{{ category }}" href=".#{{ category }}">
    <h2 class="category">{{ category_label }}</h2>
  </a>
  {% assign categorized_projects = site.projects | where: "category", category %}
  {% assign sorted_projects = categorized_projects | sort: "importance" %}
  <!-- Generate cards for each project -->
  {% if page.horizontal %}
  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
  {% endfor %}

{% else %}

<!-- Display projects without categories -->

{% assign sorted_projects = site.projects | sort: "importance" %}

  <!-- Generate cards for each project -->

{% if page.horizontal %}

  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
{% endif %}
</div>
<div class="publications">
  {% bibliography --group_by none --query @*[selected=true]* --sort_by sort_date --order descending %}
</div>
