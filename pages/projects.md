---
layout: page
title: Projects
description: Products I have designed and built, with live landing pages and public apps.
permalink: /projects/
---

{% assign projects = site.projects | sort: "order" %}
{% assign live = 0 %}
{% assign public_apps = 0 %}
{% for project in projects %}
  {% if project.links.landing %}{% assign live = live | plus: 1 %}{% endif %}
  {% if project.links.app %}{% assign public_apps = public_apps | plus: 1 %}{% endif %}
{% endfor %}

<div class="projects-showcase">
  <div class="projects-inner">
    <p class="eyebrow">Selected work</p>
    <h1>Projects</h1>
    <p class="projects-intro">Products I have designed and built, from the first idea to a live landing page. Where a product is public, its app is one click away.</p>

    <ul class="projects-stats">
      <li><strong>{{ projects | size }}</strong><span>products</span></li>
      <li><strong>{{ live }}</strong><span>live landing pages</span></li>
      <li><strong>{{ public_apps }}</strong><span>public apps</span></li>
    </ul>

    <div class="projects-grid">
      {% for project in projects %}
        {% include project-card.html project=project %}
      {% endfor %}
    </div>
  </div>
</div>
