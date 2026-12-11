---
layout: page
title: Schedule
nav_order: 2
description: Week-by-week lectures, labs, deadlines and exams.
---

# Schedule
{: .no_toc }

42 lectures over 14 weeks, three a week. Dates are **TBA** until the semester timetable is
published; week numbers are the plan. Slides and recordings appear here as they are posted.
{: .fs-5 .fw-300 }

{% for m in site.data.modules %}<span class="label label-{{ m.color }}">{{ m.id }}</span> {{ m.title }}<br>{% endfor %}

<details markdown="block">
<summary>Jump to a week</summary>
{% for w in site.data.schedule %}[Week {{ w.week }}](#week-{{ w.week }}){% unless forloop.last %} · {% endunless %}{% endfor %}
</details>

{% for w in site.data.schedule %}
<h2 class="week-heading" id="week-{{ w.week }}">Week {{ w.week }}{% if w.dates != "TBA" %} <span class="fs-3 text-grey-dk-000">{{ w.dates }}</span>{% endif %}</h2>
<div class="table-wrapper"><table class="schedule-table">
<thead><tr><th>#</th><th>Date</th><th>Topic</th><th>Reading</th><th>Materials</th></tr></thead>
<tbody>
{% for l in w.lectures %}
{%- assign mod = site.data.modules | where: "id", l.module | first -%}
<tr>
  <td>L{{ l.number }}</td>
  <td>{{ l.date }}</td>
  <td><span class="label label-{{ mod.color }}">{{ l.module }}</span> {{ l.title }}</td>
  <td>{{ l.reading }}</td>
  <td>
    {%- if l.slides != "" %}{% include link.html url=l.slides text="Slides" %}{% endif -%}
    {%- if l.video != "" %}{% if l.slides != "" %} · {% endif %}{% include link.html url=l.video text="Video" %}{% endif -%}
    {%- if l.notes != "" %}{% if l.slides != "" or l.video != "" %} · {% endif %}{% include link.html url=l.notes text="Notebook" %}{% endif -%}
    {%- if l.slides == "" and l.video == "" and l.notes == "" %}<span class="text-grey-dk-000">—</span>{% endif -%}
  </td>
</tr>
{% endfor %}
{% for e in w.events %}
{%- case e.type -%}
{%- when "lab" -%}{%- assign lc = "purple" -%}{%- assign lt = "Lab" -%}
{%- when "due" -%}{%- assign lc = "red" -%}{%- assign lt = "Due" -%}
{%- when "exam" -%}{%- assign lc = "red" -%}{%- assign lt = "Exam" -%}
{%- when "project" -%}{%- assign lc = "green" -%}{%- assign lt = "Project" -%}
{%- else -%}{%- assign lc = "grey" -%}{%- assign lt = "Note" -%}
{%- endcase -%}
<tr class="event">
  <td></td><td></td>
  <td colspan="3"><span class="label label-{{ lc }}">{{ lt }}</span> {% if e.link != "" %}<a href="{{ e.link | relative_url }}">{{ e.title }}</a>{% else %}{{ e.title }}{% endif %}</td>
</tr>
{% endfor %}
</tbody></table></div>
{% endfor %}

## Comprehensive exam

180 minutes, open book and partly software based (Python). Date as per the BITS timetable.
