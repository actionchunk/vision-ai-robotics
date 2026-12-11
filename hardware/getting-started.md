---
layout: page
title: Getting started
parent: Hardware
nav_order: 1
permalink: /hardware/getting-started/
description: Install LeRobot, connect and calibrate the SO-101, teleoperate and record.
---

# Getting started with the SO-101 and LeRobot
{: .no_toc }

From a fresh laptop to recording your first demonstration, in about two hours. Do steps 1–2 at
home before your first lab; do the rest in the lab with your team's arms.
{: .fs-5 .fw-300 }

Commands follow the official [LeRobot documentation](https://huggingface.co/docs/lerobot)
(checked December 2026). LeRobot changes quickly: if a command fails, check the
[SO-101 page](https://huggingface.co/docs/lerobot/so101) and tell the TAs so this page can be updated.
{: .note }

<details open markdown="block">
<summary>Contents</summary>
- TOC
{:toc}
</details>

## Safety rules

Read these before you power anything on.
{: .warning }

1. **Clamp the follower arm** to the table before powering it.
2. **Clear the workspace.** Keep hands, faces, cables and laptops out of the arm's reach while it moves under software control.
3. **Hold the power switch.** One team member keeps a hand near the follower's power supply during every autonomous run and unplugs it if the arm behaves unexpectedly.
4. **Start slow.** Test a new policy or script with the arm away from obstacles and people first.
5. **Never leave a powered arm unattended.** Unplug both arms when you leave the bench.
6. **Heat and stalls.** If a motor is hot, buzzing or stalled against an object, power off and let it cool.
7. **Report damage** (loose screws, cracked parts, frayed cables) to the TAs before using the arm.

## 1. Install Python and LeRobot

You need **Python 3.12**. We recommend **conda** through
[Miniforge](https://conda-forge.org/download/).

```bash
# Install Miniforge (Linux / macOS). On Windows, use the installer from the link above.
wget "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash Miniforge3-$(uname)-$(uname -m).sh

# Create and activate an environment for the course
conda create -y -n lerobot python=3.12
conda activate lerobot          # do this every time you open a new terminal

# Video decoding
conda install ffmpeg -c conda-forge

# LeRobot with recording, training and the SO-101 motor drivers
pip install 'lerobot[core_scripts,training,feetech]'
```

On Windows, we recommend WSL (Windows Subsystem for Linux). On Linux with an NVIDIA GPU, see
LeRobot's [installation guide](https://huggingface.co/docs/lerobot/installation) if your driver is older.
{: .tip }

## 2. Make a Hugging Face account

Datasets and trained policies are stored on the Hugging Face Hub.

1. Create a free account at [huggingface.co/join](https://huggingface.co/join).
2. Create an access token with **write** permission under *Settings → Access Tokens*.
3. Log in from the terminal and save your username:

```bash
hf auth login --token YOUR_TOKEN --add-to-git-credential
HF_USER=$(NO_COLOR=1 hf auth whoami | awk -F': *' 'NR==1 {print $2}')
echo $HF_USER
```

## 3. Find the USB ports

Plug in both arms' USB cables and power supplies. Then, for each arm:

```bash
lerobot-find-port
```

It asks you to unplug the USB cable and press Enter, then prints the port, for example
`/dev/ttyACM0` (Linux), `/dev/tty.usbmodem585A0076841` (macOS) or `COM3` (Windows). Write down
which port is the **follower** and which is the **leader**.

On Linux you may need to allow access first: `sudo chmod 666 /dev/ttyACM0 /dev/ttyACM1`.
{: .tip }

## 4. Set up the motors (new arms only)

Lab arms come with motors already set up; **skip this step unless a TA asks you to do it.**
Each motor needs a unique ID. This command walks you through connecting one motor at a time:

```bash
lerobot-setup-motors --robot.type=so101_follower --robot.port=/dev/ttyACM0
lerobot-setup-motors --teleop.type=so101_leader  --teleop.port=/dev/ttyACM1
```

Assembly instructions: [SO-101 guide](https://huggingface.co/docs/lerobot/so101).

## 5. Calibrate both arms

Calibration makes leader and follower agree on joint positions. Give each arm a name you will reuse
in every later command (for example, your bench number).

```bash
lerobot-calibrate \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=bench07_follower

lerobot-calibrate \
  --teleop.type=so101_leader \
  --teleop.port=/dev/ttyACM1 \
  --teleop.id=bench07_leader
```

Follow the prompts: move the arm to the middle of its range, press Enter, then move **every joint
through its full range** and press Enter again. The calibration video on the
[SO-101 page](https://huggingface.co/docs/lerobot/so101#calibrate) shows the motion.

## 6. Teleoperate

Move the leader by hand; the follower should copy it.

```bash
lerobot-teleoperate \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=bench07_follower \
  --teleop.type=so101_leader \
  --teleop.port=/dev/ttyACM1 \
  --teleop.id=bench07_leader
```

Press `Ctrl+C` to stop. If the follower jumps or moves the wrong way, stop and recalibrate.

## 7. Add the cameras

Find your cameras' indices:

```bash
lerobot-find-cameras opencv
```

Then teleoperate with both cameras shown on screen:

```bash
lerobot-teleoperate \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=bench07_follower \
  --robot.cameras="{ wrist: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, top: {type: opencv, index_or_path: 1, width: 640, height: 480, fps: 30}}" \
  --teleop.type=so101_leader \
  --teleop.port=/dev/ttyACM1 \
  --teleop.id=bench07_leader \
  --display_data=true
```

## 8. Record demonstrations

Record a few test episodes of a simple task:

```bash
lerobot-record \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=bench07_follower \
  --robot.cameras="{ wrist: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, top: {type: opencv, index_or_path: 1, width: 640, height: 480, fps: 30}}" \
  --teleop.type=so101_leader \
  --teleop.port=/dev/ttyACM1 \
  --teleop.id=bench07_leader \
  --display_data=true \
  --dataset.repo_id=${HF_USER}/so101-test \
  --dataset.num_episodes=5 \
  --dataset.single_task="Pick up the red block and place it in the bin"
```

During recording: **→** (or `n`) ends the episode early, **←** (or `r`) re-records it, **Esc**
(or `q`) stops. LeRobot adds the date and time to the dataset name and uploads it to your
Hugging Face account when you finish.

Good demonstrations matter more than many: keep cameras fixed, vary the object's position a
little, and make sure the object is visible in the camera images. For E4 you will record about 50.
{: .tip }

## 9. Train and run a policy (preview of E4)

Train an ACT policy on your dataset (use the full dataset name, including the timestamp):

```bash
lerobot-train \
  --dataset.repo_id=${HF_USER}/so101-test_YYYYMMDD_HHMMSS \
  --policy.type=act \
  --output_dir=outputs/train/act_so101_test \
  --job_name=act_so101_test \
  --policy.device=cuda \
  --policy.repo_id=${HF_USER}/act_so101_test
```

No GPU? Use the [ACT training notebook on Google Colab](https://colab.research.google.com/github/huggingface/notebooks/blob/main/lerobot/training-act.ipynb).
Use `--policy.device=mps` on an Apple Silicon Mac.

Run the trained policy on the arm (follow the [safety rules](#safety-rules)):

```bash
lerobot-rollout \
  --strategy.type=base \
  --policy.path=${HF_USER}/act_so101_test \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=bench07_follower \
  --robot.cameras="{ wrist: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, top: {type: opencv, index_or_path: 1, width: 640, height: 480, fps: 30}}"
```

## Troubleshooting

| Problem | Try this |
|:--|:--|
| `Permission denied` on the port (Linux) | `sudo chmod 666 /dev/ttyACM*`, or add yourself to the `dialout` group and log in again |
| Port not found | Check the arm's power supply is on and the USB cable carries data (try another cable) |
| Follower moves differently from leader | Recalibrate both arms with the same `--robot.id` / `--teleop.id` you use later |
| A motor is not responding | Power-cycle the arm; if it persists, tell a TA (the motor ID may need resetting) |
| Camera shows a black image or wrong camera | Re-run `lerobot-find-cameras opencv` and swap `index_or_path` values |
| Arrow keys do nothing while recording | Keep the terminal focused, or use the letters `n`, `r`, `q` |

Still stuck? Post on the course {% include link.html url=site.data.course.links.forum text="Q&A forum" %}
with the full command and error message.
