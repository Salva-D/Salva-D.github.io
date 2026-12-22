---
layout: page
title: Research
seo_title: Research and Publications
description: Publications, talks, and posters by Salvador Dzimah Castro.
permalink: /research/
nav_order: 2
new_tab_links: true
---

<section class="research-section" aria-labelledby="publications">
  <h2 id="publications">Publications</h2>
  {% if site.data.publications.size > 0 %}
  {% include publications.html entries=site.data.publications %}
  {% else %}
  <p class="research-placeholder">Papers and preprints will be listed here.</p>
  {% endif %}
</section>

<section class="research-section" aria-labelledby="talks">
  <h2 id="talks">Talks</h2>
  {% if site.data.presentations.talks.size > 0 %}
  {% include presentations.html entries=site.data.presentations.talks %}
  {% else %}
  <p class="research-placeholder">Talks and available slides will be listed here.</p>
  {% endif %}
</section>

<section class="research-section" aria-labelledby="posters">
  <h2 id="posters">Posters</h2>
  {% if site.data.presentations.posters.size > 0 %}
  {% include presentations.html entries=site.data.presentations.posters %}
  {% else %}
  <p class="research-placeholder">Posters and available PDFs will be listed here.</p>
  {% endif %}
</section>
