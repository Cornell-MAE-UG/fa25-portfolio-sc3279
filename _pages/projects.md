---
layout: default
title: Steven Chen - Portfolio
permalink: /projects/
---

<div class="gallery-container">
<div class="project-gallery">
    {% for project in site.projects %}
      <div class="gallery-item">
        <a href="{{ project.url | relative_url }}">
          {% if project.image contains "://" %}{% assign img = project.image %}{% else %}{% assign img = project.image | relative_url %}{% endif %}
          <img src="{{ img }}" alt="{{ project.title }}" />
          <p>{{ project.title}}</p>
        </a>
      </div>
    {% endfor %}
</div>
</div>