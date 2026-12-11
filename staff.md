---
layout: page
title: Staff
nav_order: 10
description: Instructors and teaching assistants.
---

# Staff

{% assign instructors = site.staffers | where: 'role', 'Instructor' %}
{% if instructors.size > 0 %}
## Instructor-in-charge

{% for staffer in instructors %}
{{ staffer }}
{% endfor %}
{% endif %}

{% assign teaching_assistants = site.staffers | where: 'role', 'Teaching Assistant' %}
{% if teaching_assistants.size > 0 %}
## Teaching assistants

{% for staffer in teaching_assistants %}
{{ staffer }}
{% endfor %}
{% endif %}

{% assign experts = site.staffers | where: 'role', 'Industry Expert' %}
{% if experts.size > 0 %}
## Industry experts

{% for staffer in experts %}
{{ staffer }}
{% endfor %}
{% endif %}
