---
layout: default
title: Specimen Images
parent: Data
nav_order: 2
---
## JPEG Specimen Files
{% for file in site.static_files %}
{% if file.path contains '/assets/data/jpeg-specimens-ch.1/' %}
- [{{ file.name }}]({{ file.path | relative_url }})
{% endif %}
{% endfor %}
