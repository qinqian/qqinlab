---
layout: page
title: software
permalink: /en/software/
lang: en
translation_key: software
description: Software and analysis workflows from the Qin AIM Lab and collaborators.
nav: true
nav_order: 5
---

Our software spans structural variation, long-read sequencing, spatial analysis, and gene regulation. Select a card for a project overview and related publications.

<div class="software-list">
  {% assign software_projects = site.projects | where: "category", "software" | sort: "importance" %}
  {% for project in software_projects %}
    <article class="software-item">
      <div>
        <h2>{{ project.title }}</h2>
        <p>{{ project.description }}</p>
      </div>
      <nav aria-label="{{ project.title }} links">
        {% if project.github %}<a href="{{ project.github }}">GitHub</a>{% endif %}
        {% if project.redirect %}<a href="{{ project.redirect }}">Website</a>{% else %}<a href="{{ project.url | relative_url }}">Project details</a>{% endif %}
      </nav>
    </article>
  {% endfor %}
</div>

## Other software and workflows

- [Pyro-Velocity](https://github.com/pinellolab/pyrovelocity) models RNA velocity and uncertainty in single-cell state predictions.
- [EchoSV](https://github.com/parklab/EchoSV) compares and merges structural variant calls across reference genomes and haplotypes.
- [SpatialESS](https://github.com/qqinlab/SpatialESS) analyzes spatial cell-cell communication.
- [CellChatESS](https://github.com/qqinlab/CellChatESS) supports spatial cell-cell communication analysis.
- [Long-read RNA-seq pipeline](https://github.com/qqinlab/longread-rnaseq-pipeline) provides a workflow for long-read transcriptomics.
- [ChiLin](https://github.com/cfce/chilin) supports ChIP-seq and DNase-seq quality control and analysis.
