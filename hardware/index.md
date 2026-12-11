---
layout: page
title: Hardware
nav_order: 6
has_children: true
has_toc: false
permalink: /hardware/
description: The robot arm, cameras and computers used in the course.
---

# Hardware
{: .no_toc }

Every lab runs on a low-cost, open-source robot arm, the **SO-101**, driven by Hugging Face's
**LeRobot** library. The same arm is used by most open VLA research (SmolVLA was trained on
community SO-100 data), so what you build here runs on the models you read about.
{: .fs-5 .fw-300 }

The final lab hardware, number of benches and GPU setup are being confirmed. This page describes
the planned setup.
{: .tbc }

<details open markdown="block">
<summary>Contents</summary>
- TOC
{:toc}
</details>

## The SO-101 arm

<img src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/lerobot/SO101_Follower.webp" alt="SO-101 follower arm" width="45%">
<img src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/lerobot/SO101_Leader.webp" alt="SO-101 leader arm" width="45%">

*Follower arm (left) and leader arm (right). Images: Hugging Face LeRobot documentation.*

The SO-101 comes as a **pair**:

- The **follower** arm does the task. It has 5 joints plus a gripper (6 Feetech STS3215 serial
  bus servos), is 3D printed, and carries a small payload of a few hundred grams.
- The **leader** arm is a matching arm you move by hand. The follower copies it in real time.
  This is how you **teleoperate** the robot and record demonstrations for imitation learning (E4)
  and VLA fine-tuning (E5).

Both arms connect to a laptop over USB through a small motor control board, and each needs its own
power supply. Designs and the bill of materials are open:
[SO-ARM100 repository](https://github.com/TheRobotStudio/SO-ARM100).

### Words you will hear

| Term | Meaning |
|:--|:--|
| Joint / DoF | One motor that rotates part of the arm. The SO-101 has 5 arm joints plus a gripper |
| End effector | The tool at the tip, here a two-finger gripper |
| Calibration | Telling the software each motor's zero position and range, so leader and follower agree |
| Teleoperation | Driving the follower by moving the leader |
| Episode | One recorded attempt at a task, from start to reset |
| Policy | A neural network that maps camera images (and an instruction) to motor commands |
| Success rate | Fraction of trials, out of 20, in which the robot completes the task |

## The team bench

Each team of three shares one bench:

| Item | Purpose |
|:--|:--|
| SO-101 follower arm and leader arm, with power supplies and USB cables | The robot and its teleoperation device |
| Two USB cameras: one on the wrist, one overhead | Robot vision. An Intel RealSense D405/D435 depth camera is optional |
| Matte backdrop and LED light panel | Repeatable lighting for inspection (E1) |
| Parts kit: blocks, washers, screws, scrap PCBs with known defects | Objects to inspect, pick and sort |
| Clamps to fix the arm to the table | Safety and repeatability |
| Your laptop | Runs LeRobot, cameras and inference |

## Computers and GPUs

| Task | What you need |
|:--|:--|
| Teleoperation, recording, OpenCV, YOLO inference | Any recent laptop (Linux, macOS or Windows) |
| Training ACT or Diffusion Policy (E4) | One GPU, or a free Google Colab GPU |
| Fine-tuning SmolVLA (E5) | One GPU with 24 GB or more, or the lab server |
| Running SmolVLA on the arm | A consumer GPU or Jetson-class device |
| Large VLAs (OpenVLA 7B, π0.5, GR00T) | Lab server or cloud; shown as demos |

GPU access (lab server or cloud allocation) will be announced before E4.
{: .tbc }

## Software stack

- **Python 3.12** and **PyTorch**
- **[LeRobot](https://huggingface.co/docs/lerobot)** for the arm, cameras, datasets, training and evaluation
- **OpenCV** for classical vision and calibration
- **Ultralytics YOLO** and **Hugging Face Transformers** for detectors and VLMs
- A free **[Hugging Face](https://huggingface.co/join)** account to store datasets and models

Next: [Getting started]({{ '/hardware/getting-started/' | relative_url }}) walks you through
installing all of this and moving the arm for the first time.
