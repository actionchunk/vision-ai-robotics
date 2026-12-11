---
layout: page
title: Resources
nav_order: 9
description: Books, papers, software and datasets for the course.
---

# Resources
{: .no_toc }

No textbook yet covers VLAs well, so Modules 3–6 run on a curated paper list. Search the title on
[arXiv](https://arxiv.org) or [Hugging Face Papers](https://huggingface.co/papers).
{: .fs-5 .fw-300 }

## Further books

| Book | Modules | Why read it |
|:--|:--|:--|
| Simon J. D. Prince, [*Understanding Deep Learning*](https://udlbook.github.io/udlbook/) (MIT Press, 2023) | M3, M5 | Clear modern account of CNNs, transformers, diffusion and flow models |
| Peter Corke, *Robotics, Vision and Control: Fundamental Algorithms in Python* (3rd ed., 2023) | M1, M2, M4 | Camera models, calibration, visual servoing and arm kinematics in Python |
| Kevin M. Lynch and Frank C. Park, [*Modern Robotics*](https://hades.mech.northwestern.edu/index.php/Modern_Robotics) (2017) | M4 | Compact kinematics and motion planning, with video lectures |
| Russ Tedrake, [*Robotic Manipulation*](https://manipulation.csail.mit.edu/) (MIT course notes) | M4, M5 | Perception for grasping, imitation learning and foundation models for manipulation |
| Christopher M. Bishop and Hugh Bishop, *Deep Learning: Foundations and Concepts* (2024) | M3, M5 | Up-to-date chapters on transformers and generative models |

## Paper reading list

| Paper | Year | Module | Read for |
|:--|:--|:--|:--|
| ViT: An Image is Worth 16x16 Words | 2020 | M3 | Transformer vision backbone |
| DINOv2 | 2023 | M3 | Self-supervised visual features used in VLAs |
| Segment Anything (SAM) | 2023 | M3 | Promptable segmentation |
| ACT / ALOHA: Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware | 2023 | M4 | Action chunking, low-cost teleoperation |
| Diffusion Policy | 2023 | M4 | Generative action models |
| CLIP | 2021 | M5 | Contrastive vision–language pretraining |
| LLaVA: Visual Instruction Tuning | 2023 | M5 | How a VLM is assembled |
| Qwen3-VL Technical Report | 2025 | M5 | A current open VLM with grounding |
| Grounding DINO | 2023 | M5 | Open-vocabulary detection |
| SayCan: Do As I Can, Not As I Say | 2022 | M5 | Language models as robot planners |
| Code as Policies | 2022 | M5 | LLM-written robot programs |
| RT-2 | 2023 | M5 | The first VLA: actions as tokens |
| Open X-Embodiment | 2023 | M5 | Cross-robot datasets |
| Octo | 2024 | M5 | Open generalist policy |
| OpenVLA | 2024 | M5 | Open 7B VLA |
| OpenVLA-OFT | 2025 | M5 | Efficient VLA fine-tuning recipe |
| π0 | 2024 | M5 | Flow-matching action expert |
| π0.5 | 2025 | M5 | Open-world generalisation |
| SmolVLA | 2025 | M5 | Small VLA for SO-100 class arms |
| GR00T N1 | 2025 | M5 | Dual-system VLA |
| Gemini Robotics | 2025 | M5 | Embodied reasoning (closed model, for comparison) |
| WinCLIP | 2023 | M6 | Zero-shot industrial anomaly detection |

## Software

- [LeRobot](https://github.com/huggingface/lerobot) and its [documentation](https://huggingface.co/docs/lerobot): teleoperation, datasets, training and evaluation (ACT, Diffusion Policy, SmolVLA, π0/π0.5, GR00T and more)
- [OpenCV](https://opencv.org/), [PyTorch](https://pytorch.org/), [Ultralytics YOLO](https://docs.ultralytics.com/), [Hugging Face Transformers](https://huggingface.co/docs/transformers)
- [openpi](https://github.com/Physical-Intelligence/openpi) for π0 and π0.5

## Datasets

- [MVTec AD](https://www.mvtec.com/company/research/datasets/mvtec-ad) and [VisA](https://github.com/amazon-science/spot-diff): industrial anomaly detection
- [DeepPCB](https://github.com/tangsanli5201/DeepPCB): PCB defect detection
- [LeRobot datasets on the Hugging Face Hub](https://huggingface.co/datasets?other=LeRobot): community robot demonstrations, many on SO-100/SO-101
- [LIBERO](https://libero-project.github.io/): simulated benchmark for VLAs

## Courses we learned from

- [CS231n: Deep Learning for Computer Vision](https://cs231n.stanford.edu/), Stanford
- [Robotic Manipulation](https://manipulation.csail.mit.edu/), MIT
- Robotics and Perception, University of Pennsylvania
