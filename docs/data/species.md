---
layout: default
title: Species list
parent: Data
nav_order: 1
---

# Species list

{% assign fish = site.data["LACMA-fish-data-2026"] %}

<div class="table-wrapper">
<table>
  <thead>
    <tr>
    {% for column in fish[0] %}
      <th>{{ column[0] }}</th>
    {% endfor %}
    </tr>
  </thead>
  <tbody>
  {% for row in fish %}
    <tr>
    {% for cell in row %}
      <td>{{ cell[1] }}</td>
    {% endfor %}
    </tr>
  {% endfor %}
  </tbody>
</table>
</div>

[Download the Excel file]({{ '/assets/data/LACMA-fish-data-2026.xlsx' | relative_url }}){: .btn .btn-primary }
