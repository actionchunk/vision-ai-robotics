---
layout: page
title: Videos & demos
nav_order: 5
description: Lecture recordings, lab demonstrations and hardware walkthroughs.
---

# Videos & demos
{: .no_toc }

Lab demonstrations, hardware walkthroughs and lecture recordings. Videos are added as they are
recorded{% if site.data.course.links.youtube_playlist != "#" %}; the full set is in the
[YouTube playlist]({{ site.data.course.links.youtube_playlist }}){% endif %}.
{: .fs-5 .fw-300 }

{% assign sections = "lab-demo|Lab demonstrations,hardware|Hardware walkthroughs,case-study|Case studies and industry talks" | split: "," %}
{% for s in sections %}
{% assign key = s | split: "|" | first %}{% assign label = s | split: "|" | last %}
{% assign vids = site.data.videos | where: "section", key %}
{% if vids.size > 0 %}
## {{ label }}

<div class="video-grid">
{% for v in vids %}
<div>
{% include youtube.html url=v.url title=v.title %}
<p class="fs-3 fw-500">{{ v.title }}</p>
</div>
{% endfor %}
</div>
{% endif %}
{% endfor %}

## Lecture recordings

{% assign recorded = 0 %}
<ul>
{% for w in site.data.schedule %}{% for l in w.lectures %}{% if l.video != "" %}{% assign recorded = recorded | plus: 1 %}
<li><a href="{{ l.video }}" target="_blank" rel="noopener">L{{ l.number }}: {{ l.title }}</a></li>
{% endif %}{% endfor %}{% endfor %}
</ul>
{% if recorded == 0 %}
Recordings will be linked here, and on the [Schedule]({{ '/schedule/' | relative_url }}), after each lecture.
{% endif %}
