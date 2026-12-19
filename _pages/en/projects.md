---
layout: page
title: projects
permalink: /en/projects/
lang: en
translation_key: projects
description: Research themes and software developed by the Qin AIM Lab.
nav: true
nav_order: 4
display_categories: [research, software]
horizontal: false
---

The **Qin AIM Lab** builds computational methods at the interface of AI and multi-omics, with a focus on spatial transcriptomics, RNA velocity and cell fate prediction, long-read sequencing, cancer and clinical genomics, and regulatory genomics. Below are the lab's main **research directions** and the **open-source software** we develop and maintain. Each card links to a short overview and the related publications.

<!-- pages/projects.md -->
<div class="projects">
{% if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {% for category in page.display_categories %}
  <a id="{{ category }}" href=".#{{ category }}">
    <h2 class="category">{{ category }}</h2>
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
