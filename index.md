---
layout: home
title: Home
nav_order: 1
permalink: /
seo:
  type: Course
  name: Vision AI for Robotics/Industrial Application
---

# Vision AI for Robotics/Industrial Application
{: .mb-2 }
{{ site.data.course.code }} · {{ site.data.course.title }} · {{ site.data.course.institute }} · {{ site.data.course.semester }}
{: .fs-5 .fw-300 }

How do robots see, understand instructions and act? This course goes from cameras and classical
computer vision, through deep learning for industrial inspection, to **vision-language models
(VLMs)** and **vision-language-action models (VLAs)** that turn a sentence like
*"put the defective board in the reject bin"* into robot motion. Every lab ends with a real
low-cost robot arm, the **SO-101**, doing something measurable.
{: .fs-4 }

[Schedule]({{ '/schedule/' | relative_url }}){: .btn .btn-primary .mr-2 }
[Labs]({{ '/labs/' | relative_url }}){: .btn .mr-2 }
[Hardware: getting started]({{ '/hardware/getting-started/' | relative_url }}){: .btn }

{% assign announcements = site.announcements | reverse %}
{% for announcement in announcements limit: 2 %}
{{ announcement }}
{% endfor %}
[All announcements]({{ '/announcements/' | relative_url }})

<div class="home-cards">
  <a href="{{ '/schedule/' | relative_url }}"><strong>Schedule</strong>42 lectures, week by week, with slides, videos and readings.</a>
  <a href="{{ '/modules/' | relative_url }}"><strong>Course content</strong>Six modules, from industrial imaging to VLAs, and what you will learn in each.</a>
  <a href="{{ '/labs/' | relative_url }}"><strong>Labs</strong>Six hands-on experiments (E1–E6) on the SO-101 arm with LeRobot.</a>
  <a href="{{ '/videos/' | relative_url }}"><strong>Videos &amp; demos</strong>Lecture recordings and lab demonstrations.</a>
  <a href="{{ '/hardware/' | relative_url }}"><strong>Hardware</strong>The arm, cameras and computers we use, and how to get them running.</a>
  <a href="{{ '/submissions/' | relative_url }}"><strong>Submissions</strong>Where and how to hand in labs and the case-study project.</a>
</div>

## At a glance

| Item | Details |
|:--|:--|
| Course | {{ site.data.course.title }} ({{ site.data.course.code }}) |
| Lectures | {{ site.data.course.lectures }}, {{ site.data.course.lecture_room }} |
| Lab | {{ site.data.course.lab_slot }}, {{ site.data.course.lab_room }} |
| Office hours | {{ site.data.course.office_hours }} |
| Q&A and submissions | {% include link.html url=site.data.course.links.classroom text="Google Classroom" %} |
| Evaluation | Labs 20% · Case study 25% · Mid-semester 20% · Comprehensive 35% ([details]({{ '/syllabus/' | relative_url }})) |

## What you will be able to do

By the end of the course you will be able to:

1. **CO1** Apply principles of computer vision, image processing and industrial imaging systems to analyze and interpret image data.
2. **CO2** Design and implement AI and deep learning models for automated defect detection and object recognition in industrial applications.
3. **CO3** Develop intelligent Vision AI systems that integrate multimodal AI, NLP and/or generative AI for automated industrial applications.
4. **CO4** Show hands-on proficiency and industry readiness by building and deploying AI-driven vision systems in labs, industrial case studies and projects.

## Prerequisites

Comfort with Python and basic linear algebra and probability. Prior deep learning is helpful but
not required: Module 3 covers what you need. No robotics background is assumed.
{: .note }
