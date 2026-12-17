---
layout: default
title: Specimen Images
parent: Data
nav_order: 2
---
## JPEG Specimen Files
<style>
  .gallery { display: grid; grid-template-columns: repeat(auto-fill, minmax(150px, 1fr)); gap: 12px; }
  .gallery a { text-decoration: none; text-align: center; font-size: 12px; }
  .gallery img { width: 100%; height: 150px; object-fit: cover; border-radius: 6px; border: 1px solid #ddd; }
</style>

<div class="gallery">
{% for file in site.static_files %}
  {% if file.path contains '/assets/data/jpeg-specimens-ch.1/' %}
    {% assign ext = file.extname | downcase %}
    {% if ext == '.jpg' or ext == '.jpeg' or ext == '.png' or ext == '.gif' %}
      <a href="{{ file.path | relative_url }}" target="_blank">
        <img src="{{ file.path | relative_url }}" alt="{{ file.name }}" loading="lazy">
        <div>{{ file.name }}</div>
      </a>
    {% endif %}
  {% endif %}
{% endfor %}
</div>
