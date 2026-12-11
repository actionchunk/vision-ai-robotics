---
layout: page
title: Simulation
parent: Hardware
nav_order: 2
permalink: /hardware/simulation/
description: Running labs in simulation when arm time is short.
---

# Simulation
{: .no_toc }

Every lab has a simulation path, so you can prepare before your arm slot or continue when the
hardware is busy. Simulation is a fallback, not a replacement: graded demos are on the real arm
unless announced otherwise.
{: .fs-5 .fw-300 }

## SO-101 in MuJoCo

LeRobot treats a simulator as just another robot: replace the real follower's `--robot.*`
options with `--robot.type=sim --robot.env.*` and the rest of the command stays the same. You can
even drive a simulated SO-101 with your real leader arm.

- Try it in the browser first: [SO-101 tabletop MuJoCo Space](https://huggingface.co/spaces/lerobot/so101-tabletop-mujoco)
- Details: [LeRobot simulation guide](https://huggingface.co/docs/lerobot/simulation)

## LIBERO, for evaluating VLAs (E5)

[LIBERO](https://huggingface.co/docs/lerobot/libero) is a standard simulated benchmark for
language-conditioned manipulation (Linux only). In E5 you evaluate your fine-tuned VLA here first:

```bash
pip install 'lerobot[libero,smolvla]'

lerobot-eval \
  --policy.path=lerobot/smolvla_libero \
  --env.type=libero --env.task=libero_spatial --env.task_ids='[0]' \
  --rename_map='{"observation.images.image": "observation.images.camera1", "observation.images.image2": "observation.images.camera2"}' \
  --eval.n_episodes=10 --eval.batch_size=1 \
  --policy.device=cuda \
  --output_dir=outputs/eval_libero
```

## No GPU

Use the LeRobot notebooks on Google Colab:

- [Train ACT](https://colab.research.google.com/github/huggingface/notebooks/blob/main/lerobot/training-act.ipynb)
- [Train SmolVLA](https://colab.research.google.com/github/huggingface/notebooks/blob/main/lerobot/training-smolvla.ipynb)
