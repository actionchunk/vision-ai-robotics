---
layout: page
title: Course content
nav_order: 3
description: The six modules, their topics and learning outcomes.
---

# Course content
{: .no_toc }

Six modules and 42 lectures. Classical vision is taught as the perception front end of a robot;
the second half of the course is about robot learning, VLMs and VLAs.
{: .fs-5 .fw-300 }

{% for m in site.data.modules %}
## <span class="label label-{{ m.color }}">{{ m.id }}</span> {{ m.title }}

**Lectures:** {{ m.lectures }} · **Reading:** {{ m.reading }}

{{ m.topics }}

**Learning outcome.** {{ m.outcome }}

{% endfor %}

---

Full lecture-by-lecture topics, slides and recordings are on the [Schedule]({{ '/schedule/' | relative_url }}).
Books and the paper reading list are on [Resources]({{ '/resources/' | relative_url }}).
