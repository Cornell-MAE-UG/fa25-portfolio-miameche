---
layout: default
title: Projects
permalink: /projects/
---

<div class="gallery-container">
<div class="project-gallery">
    <div class="gallery-item" style="max-height: none; min-width: 0;">
      <a href="{{ '/projects/2026-blade-design/' | relative_url }}">
        <img src="{{ '/assets/images/blade-design-cad.png' | relative_url }}" alt="Wind turbine blade CAD model" style="height: auto; aspect-ratio: 4 / 3; object-fit: contain; background: white;" />
        <p style="margin: 10px 0 14px; font-weight: 700;">Wind Turbine Blade Design &amp; Testing</p>
      </a>
    </div>
    {% for project in site.projects %}
      {% if project.url == '/projects/2026-blade-design/' or project.path contains '2026-blade-design.md' %}{% continue %}{% endif %}
      <div class="gallery-item">
        <a href="{{ project.url | relative_url }}">
          <img src="{{ project.image | relative_url }}" alt="{{ project.title }}" />
          <p>{{ project.title}}</p>
        </a>
      </div>
    {% endfor %}
</div>
</div>