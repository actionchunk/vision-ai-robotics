---
layout: page
title: Labs
nav_order: 4
has_children: true
has_toc: false
permalink: /labs/
description: Six hands-on experiments on the SO-101 arm with LeRobot.
---

# Labs

Six experiments, each about two weeks long. Every lab ends with a **measured robot task**:
the arm does something, and you report its success rate over 20 trials. Teams of three share one
SO-101 leader–follower pair. Every lab also has a **simulation path** for when arm time is short.
{: .fs-5 .fw-300 }

| Lab | Weeks | Title | Robot outcome | Graded |
|:--|:--|:--|:--|:--|
| [E1]({{ '/labs/e1/' | relative_url }}) | 2–3 | Imaging, calibration and scripted picking | Pick a marked block and place it in a bin | Setup lab, not graded |
| [E2]({{ '/labs/e2/' | relative_url }}) | 5–6 | Deep learning defect detection and pick-and-sort | Sort good vs defective parts into two bins | Yes |
| [E3]({{ '/labs/e3/' | relative_url }}) | 8–9 | VLM inspection and language-grounded picking | "Pick the scratched washer" | Yes |
| [E4]({{ '/labs/e4/' | relative_url }}) | 9–10 | Teleoperation and imitation learning | A learned policy does pick-and-place | Yes |
| [E5]({{ '/labs/e5/' | relative_url }}) | 11–13 | Fine-tuning a vision-language-action model | One policy follows several instructions | Yes |
| [E6]({{ '/labs/e6/' | relative_url }}) | 13–14 | AOI with VLMs and robotic reject handling | Remove boards flagged as defective | Yes |

## Grading

Labs are worth **20%** of the course. E1 is a compulsory setup lab and is not graded. Of E2–E6,
your **best 3 of 5** count. Each graded lab is marked on a short report, your code, and a live
demo with the success rate over 20 trials.

## Before your first lab

1. Read [Hardware]({{ '/hardware/' | relative_url }}) and follow [Getting started]({{ '/hardware/getting-started/' | relative_url }}) on your laptop.
2. Read the [safety rules]({{ '/hardware/getting-started/#safety-rules' | relative_url }}).
3. Join the course {% include link.html url=site.data.course.links.classroom text="Google Classroom" %} and {% include link.html url=site.data.course.links.github_classroom text="GitHub Classroom" %}.
