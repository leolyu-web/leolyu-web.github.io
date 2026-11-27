---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

👋 **Hi there! I am Junlin (Leo) Lyu.**

I am an **Embodied Intelligence Research Engineer** on the Pre-training team at **Noematrix**, where I work on large-scale pre-training for embodied intelligence.

Previously, I received my M.S. in Mechanical Engineering (Robotics and Control) from Columbia University in the City of New York (GPA: 3.98/4.00), where I was a Graduate Researcher in the [Creative Machines Lab](https://www.creativemachineslab.com) under the supervision of [Prof. Hod Lipson](https://scholar.google.com/citations?user=F_Go4V4AAAAJ&hl=en&oi=ao).

## 🤖 Research Interests

My research focuses on **robotics** and **machine learning**, with key interests in:

* **Robot Manipulation:** dexterous, bimanual, contact-rich manipulation
* **Embodied Foundation Models:** large-scale pre-training of VLA and world-action models
* **Robot Learning:** imitation learning from human demonstrations and non-embodied data

## 🌟 Research and Highlights

## Noe-0: An Embodied Foundation Model Trained End-to-End on Non-Embodied Data
<video class="align-right" width="350" style="max-width:100%;height:auto;" autoplay loop muted playsinline preload="metadata" poster="/images/noe0/noe0_teaser_poster.jpg"><source src="/images/noe0/noe0_teaser.mp4" type="video/mp4"></video>

Noe-0 is Noematrix's embodied foundation model for dexterous bimanual manipulation. Instead of relying on robot teleoperation for post-training, it learns from **non-embodied human data** in both pre-training and post-training, keeping natural motion knowledge intact. The model performs **implicit world imagination and action planning jointly** in one shared representation, and is backed by a full-stack loop of real-world data collection (~97k hours across 47 cities), data governance, and traceable training infrastructure.

_Noematrix Team_

[[Research Blog]](https://lab.noematrix.ai/blog/1-noe-0-research-preview/)
<div style="clear:both;"></div>

## Eye, Robot: Learning Expressive Gaze Dynamics via a VLM-Guided Transformer-VAE
<video class="align-right" width="350" style="max-width:100%;height:auto;" autoplay loop muted playsinline preload="metadata" poster="/images/eye_robot/eye_robot_gif_poster.jpg"><source src="/images/eye_robot/eye_robot_gif.mp4" type="video/mp4"></video>

We proposed a novel **Vision-Language-Action (VLA)** architecture that decouples reasoning (VLM) from motor control to synthesize realistic humanoid gaze. I engineered an automated pipeline using Google MediaPipe to create a custom dataset of 52 blendshape parameters and trained a conditional Action Transformer to predict 11-DoF joint trajectories. The system was validated in a high-fidelity MuJoCo simulation and achieved real-time interaction (>60Hz) with human-like attention switching.


_Yuhang Hu\*, **Junlin Lyu**\*, Yuan Fang, Xiaoying Shen, Lechen Zhang, Jiong Lin, Judah Goldfeder, Steven Tian, Hod Lipson_ (* Equal contribution)

**Accepted to CoRL 2026**

[[Paper]](https://arxiv.org/abs/2610.19635) [[Youtube Video Link]](https://youtu.be/KH84q1I_Few)
<div style="clear:both;"></div>

## Generative Video Synthesis of Kinematic Mechanisms
<video class="align-right" width="350" style="max-width:100%;height:auto;" autoplay loop muted playsinline preload="metadata" poster="/images/kinematic/kinematic_2_gif_poster.jpg"><source src="/images/kinematic/kinematic_2_gif.mp4" type="video/mp4"></video>

Building on previous work that treated mechanism design as image generation, we reformulated kinematic synthesis as a Video Generation task to capture the full temporal dynamics of planar linkages. We developed a unified dataset of complex mechanisms and trained a Video Generation Model to synthesize novel topologies from motion and velocity profiles. This end-to-end framework bypasses manual analytical derivations, enabling rapid generative design of multi-joint systems from raw trajectories.


_Paper Coming Soon !!!_ 
<div style="clear:both;"></div>

## Reverse Joint Quadruped Robot       
<video class="align-right" width="350" style="max-width:100%;height:auto;" autoplay loop muted playsinline preload="metadata" poster="/images/robo_studio/robo_stu_2_gif_poster.jpg"><source src="/images/robo_studio/robo_stu_2_gif.mp4" type="video/mp4"></video>

I designed and fabricated a bio-inspired, parallel-mechanism quadruped robot. To achieve stable locomotion, I built high-fidelity simulation environments in MuJoCo and PyBullet and implemented **Deep Reinforcement Learning (PPO)**. The optimized gait control policies enabled the robot to navigate uneven terrain and reach a maximum speed of 39.6 cm/s in the real world. 

_**Junlin Lyu**_

[[Youtube Video Link]](https://youtu.be/xk6qtAcfuZM)
<div style="clear:both;"></div>

## Design and Modeling of a 3-RRR Parallel Ankle Rehabilitation Robot 
<video class="align-right" width="350" style="max-width:100%;height:auto;" autoplay loop muted playsinline preload="metadata" poster="/images/RRR_ankles/ankle_gif_poster.jpg"><source src="/images/RRR_ankles/ankle_gif.mp4" type="video/mp4"></video>

We developed a wearable ankle rehabilitation robot using a 3-RRR spherical parallel mechanism. We complete the engineering pipeline from mechanical design in SolidWorks, 3D-printed prototyping, Lagrangian dynamics modeling, to MATLAB simulation of compliance-modulated PID control.

_**Junlin Lyu**\*, Siyuan Zhang\*, Yufei Zhang\*, Sunil K. Agrawal_ (* Equal contribution) 

[[Paper]](https://drive.google.com/file/d/1T6IrTYDKOxq2Xz9ZaFiCH0laaQEtKPKN/view?usp=sharing)
<div style="clear:both;"></div>


## 👨‍🏫 Teaching

**Teaching Assistant, Robotics Studio** (Columbia University, Fall 2025)

*Instructor: Prof. Hod Lipson*
* Mentored students through the full robot development lifecycle, from CAD design and 3D printing to achieving stable walking locomotion in physical prototypes.
* Developed course materials and GitHub repositories, creating technical tutorials on **MuJoCo simulation and parameter optimization algorithms**. [[Mujoco Introduction repositories]](https://github.com/leolyu-web/Robotics_studio_Mujoco_Intro)
* Instructed on **Deep Reinforcement Learning**, creating presentation class materials and GitHub repositories for training custom policies using Gymnasium and Stable-Baselines3 for their own robot. [[Reinforcement Learning Mujoco repositories]](https://github.com/leolyu-web/Robotics_studio_RL_PPO)

## 🛠️ Technical Skills

* **Programming & Development Tools:** Python, C/C++, MATLAB, LaTeX, Linux, Git, Xcode, VScode
* **Robotics & AI:** ROS2, MuJoCo, Isaac Lab, PyBullet, Unreal Engine, PyTorch, Simulink
* **Design & Engineering:** Fusion 360,SolidWorks, AutoCAD, FEA (FEMM)
* **Spoken Languages:** English, Mandarin, German

---

Feel free to explore my website to learn more about my work!