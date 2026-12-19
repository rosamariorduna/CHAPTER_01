---
layout: default
title: Species list
parent: Data
nav_order: 1
---

# Species list

<div class="table-wrapper">
<table>
  <thead>
    <tr>
    {% for column in site.data.lacma_fish_data_2026[0] %}
      <th>{{ column[0] }}</th>
    {% endfor %}
    </tr>
  </thead>
  <tbody>
  {% for row in site.data.lacma_fish_data_2026 %}
    <tr>
    {% for cell in row %}
      <td>{{ cell[1] }}</td>
    {% endfor %}
    </tr>
  {% endfor %}
  </tbody>
</table>
</div>

[Download the Excel file]({{ '/assets/data/LACM-fish-data-2026.xlsx' | relative_url }}){: .btn .btn-primary }
