---
layout: page
title: Projects
description: Products I have built, with links to their landing pages and apps.
permalink: /projects/
---

<div class="projects-page">
  <h1>Projects</h1>

  <p class="projects-intro">Products I have designed and built. Each one links to its landing page and, where it is public, to the app.</p>

  <div class="projects-grid">
    {% assign projects = site.projects | sort: "order" %}
    {% for project in projects %}
      {% include project-card.html project=project %}
    {% endfor %}
  </div>
</div>
