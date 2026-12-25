---
layout: page
permalink: /experiences/
title: experiences
description: "[placeholder]"
nav: false
nav_order: 3
published: false
---

<!-- _pages/experiences.md -->
<div class="experiences">
{% assign sorted_experiences = site.experiences | sort: "importance" %}
{% for experience in sorted_experiences %}
  <div class="experience mb-4">
    <h2>{{ experience.title }}</h2>
    <p><em>{{ experience.period }}</em></p>
    {% if experience.img %}
      {% include figure.liquid path=experience.img title=experience.title class="img-fluid rounded z-depth-1" %}
    {% endif %}
    <div>{{ experience.description | markdownify }}</div>
    {% if experience.link %}
      {% if experience.link contains "://" %}
        <p><a href="{{ experience.link }}" target="_blank" rel="external nofollow noopener">Link</a></p>
      {% else %}
        <p><a href="{{ experience.link | relative_url }}">Link</a></p>
      {% endif %}
    {% endif %}
  </div>
{% endfor %}
</div>
