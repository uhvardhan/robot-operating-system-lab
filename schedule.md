---
layout: page
title: Schedule
permalink: /schedule/
hide_title: true
wide: true
---

{%- comment -%}
  One row per week, from _data/schedule.yml: Week, Date, Experiment, Files and
  Additional Resources. There is no key under the table.

  A week with neither dates nor an experiment is a slot still waiting to be
  filled in, so it is left out. Until at least one week has something, the page
  says so instead of printing an empty table.

  Cells that would print an em dash carry .is-empty, so the phone layout, which
  stacks each week as a block, can leave them out. A week with nothing but its
  dates carries .is-blank, so on phones it is a single line.

  `session`, `notes` and `scripts` are the names the Sensors and Actuators Lab
  site uses. They are read too, so an entry copied from there works unchanged.
{%- endcomment -%}
{%- assign weeks = "" | split: "" -%}
{%- for w in site.data.schedule -%}
  {%- assign exp = w.experiment | default: w.session -%}
  {%- if exp and exp != "" -%}{%- assign weeks = weeks | push: w -%}
  {%- elsif w.dates and w.dates.size > 0 -%}{%- assign weeks = weeks | push: w -%}
  {%- endif -%}
{%- endfor -%}
{%- capture dash -%}<span class="t-mono">—</span>{%- endcapture -%}

{% if weeks.size == 0 %}
<p class="narrow">The week-by-week schedule will be posted before the first laboratory session.</p>
{% else %}
<div class="table-scroll" markdown="0">
<table class="schedule">
  <thead>
    <tr>
      <th class="t-week">Week</th>
      <th class="t-date">Date</th>
      <th class="t-exp">Experiment</th>
      <th class="t-files">Files</th>
      <th class="t-res">Additional Resources</th>
    </tr>
  </thead>
  <tbody>
  {%- for w in weeks %}
    {%- assign exp = w.experiment | default: w.session -%}
    {%- assign files = "" | split: "" -%}
    {%- if w.files -%}{%- assign files = files | concat: w.files -%}{%- endif -%}
    {%- if w.notes -%}{%- assign files = files | concat: w.notes -%}{%- endif -%}
    {%- if w.scripts -%}{%- assign files = files | concat: w.scripts -%}{%- endif -%}
    {%- assign only_dates = true -%}
    {%- if exp and exp != "" -%}{%- assign only_dates = false -%}{%- endif -%}
    {%- if files.size > 0 -%}{%- assign only_dates = false -%}{%- endif -%}
    {%- if w.resources and w.resources.size > 0 -%}{%- assign only_dates = false -%}{%- endif %}
    <tr{% if only_dates %} class="is-blank"{% endif %}>
      <td class="t-week"><span class="t-week__num">{{ w.week }}</span></td>
      {%- if w.dates and w.dates.size > 0 %}
      <td class="t-date"><ul class="bare">{% for d in w.dates %}<li>{{ d }}</li>{% endfor %}</ul></td>
      {%- else %}
      <td class="t-date is-empty">{{ dash }}</td>
      {%- endif -%}
      {%- if exp and exp != "" %}
      <td class="t-exp">{{ exp }}</td>
      {%- else %}
      <td class="t-exp is-empty">{{ dash }}</td>
      {%- endif -%}
      {%- if files.size > 0 %}
      <td class="t-files" data-label="Files"><ul class="bare">{% for f in files %}<li><a href="{{ f.url | relative_url }}">{{ f.name }}</a></li>{% endfor %}</ul></td>
      {%- else %}
      <td class="t-files is-empty">{{ dash }}</td>
      {%- endif -%}
      {%- if w.resources and w.resources.size > 0 %}
      <td class="t-res" data-label="Additional Resources"><ul class="bare">{% for f in w.resources %}<li><a href="{{ f.url | relative_url }}">{{ f.name }}</a></li>{% endfor %}</ul></td>
      {%- else %}
      <td class="t-res is-empty">{{ dash }}</td>
      {%- endif %}
    </tr>
  {%- endfor %}
  </tbody>
</table>
</div>
{% endif %}
