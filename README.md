<div align="center">

# See, Plan, Act: Aligning Task Progress and Action Execution in GUI Reinforcement Learning

[![arXiv](https://img.shields.io/badge/arXiv-2612.05569-b31b1b.svg)](https://arxiv.org/abs/2612.05569)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Code](https://img.shields.io/badge/Code_%26_Data-Coming_Soon-orange.svg)](#release-roadmap)
[![Models](https://img.shields.io/badge/Checkpoints_(4B_%26_9B)-Coming_Soon-purple.svg)](#release-roadmap)

</div>

---

## Overview

Reinforcement learning (RL) enables multimodal GUI agents to complete multi-step tasks from binary task-completion rewards. However, in long-horizon GUI control, standard outcome-based GRPO faces two fundamental credit-assignment challenges:

1. **Across steps:** A shared trajectory-level outcome advantage penalizes valid preparatory steps and partial progress in failed trajectories ($R = 0$) while reinforcing irrelevant detours in successful ones ($R = 1$). Moreover, identical terminal rewards within a rollout group yield zero advantages.
2. **Within each step:** GUI agents generate both a *plan* stating the intended operation and a structured *action* specifying coordinates or text arguments; assigning a single step score conflates sound planning with faulty screen execution (e.g., a misplaced tap).

<p align="center">
  <img src="assets/motivation.png" width="96%" alt="Motivation of SPACE"/>
</p>

We propose **SPACE** (**S**ee–**P**lan–**A**ct **C**redit Assignment), a fine-grained two-level RL framework for long-horizon GUI agents that requires **no auxiliary reward models** and incurs **zero deployment overhead**:

- **See (Online Rollout Evidence):** Collects two complementary signals during online RL—executable state checks tracking subgoal attainment and regression across steps, and before–after screenshots providing visual evidence of immediate action execution.
- **Plan (Progress-Anchor Credit Assignment Across Steps):** Identifies progress anchors where task conditions change, distributes positive progress credit backward across preceding segments with temporal decay to reward preparatory operations, and penalizes regressions locally at the step where they occur while conserving total credit ($\sum_t C_t = \Phi_T - \Phi_0$).
- **Act (Sign-Preserving Execution Reweighting Within Each Step):** Reuses the frozen rollout policy snapshot $\pi_{\mathrm{old}}$ to verify whether each executed action fulfilled its stated plan from before–after screenshots, scaling action-token advantage magnitudes under high confidence while strictly preserving task-advantage signs and leaving plan-token advantages unchanged.

<p align="center">
  <img src="assets/framework.png" width="98%" alt="Overview of SPACE"/>
</p>

---

## Key Results

Trained on **844 GUI tasks** with executable intermediate and terminal state checks across 52 mobile applications (including 276 cross-app workflows) and evaluated across four interactive GUI benchmarks (**AndroidWorld**, **MobileWorld**, **MobileGym**, and **MobileGym++**):

- **State-of-the-art scaling at 9B:** On `Qwen3.5-9B`, **SPACE** leads all four benchmarks, achieving **78.2%** Pass@1 (**86.2%** Pass@3) on AndroidWorld, **40.5%** on MobileWorld, **45.6%** SR on MobileGym, and **42.2%** SR on MobileGym++—surpassing GRPO by **5.7** average percentage points as well as much larger models including `GUI-Owl-1.5-32B` and closed-weight `MAI-UI-235B-A22B`.
- **Collapse-free RL training at 4B:** Whereas outcome-only GRPO on `Qwen3-VL-4B-Instruct` suffers length inflation and episode-abort collapse (44.5% aborts), **SPACE** maintains stable training (≤ 3.1% aborts), improving average task success over GRPO by **14.3** percentage points (**+21.8** points on AndroidWorld Pass@1) and outperforming 7B–32B open-source baselines on both MobileGym suites.
- **Strong gains on hard long-horizon workflows:** Both 4B and 9B variants outperform open-source baselines across all difficulty strata (L1–L4).

| Model / Method | AndroidWorld Pass@1 | AndroidWorld Pass@3 | MobileWorld GUI | MobileGym SR | MobileGym PR | MobileGym++ SR | MobileGym++ PR |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| *Commercial & Open-Weight Baselines* | | | | | | | |
| MAI-UI-235B-A22B | 76.7 | – | 39.7 | – | – | – | – |
| GUI-Owl-1.5-32B | 69.4 | – | 40.2 | 19.1 | 30.5 | 15.8 | 25.5 |
| UI-Venus-1.5-8B | 73.7 | – | 22.2 | 15.6 | 26.7 | 15.8 | 26.0 |
| MAI-UI-8B | 70.7 | – | 27.5 | 21.5 | 31.7 | 14.0 | 21.4 |
| OpenMobile-1-8B | 64.7 ±3.2 | 78.0 | 17.7 | 17.6 | 28.2 | 6.1 | 19.2 |
| *Controlled Comparisons — 4B Backbone* | | | | | | | |
| Qwen3-VL-4B-Instruct | 13.5 ±2.0 | 16.4 | 8.3 ±0.5 | 9.3 ±0.2 | 17.6 ±2.2 | 3.3 ±1.2 | 9.1 ±1.5 |
| + SFT | 33.3 ±2.2 | 53.5 | **17.9 ±1.5** | 25.9 ±0.8 | 37.3 ±0.5 | 15.0 ±1.9 | 24.3 ±2.9 |
| + GRPO | 28.4 ±2.6 | 44.8 | 4.3 ±1.5 | 17.2 ±2.3 | 29.3 ±1.5 | 9.9 ±1.5 | 23.1 ±3.0 |
| **+ SPACE (Ours, 4B)** | **50.3 ±3.5** | **63.8** | 17.4 ±2.7 | **27.5 ±1.5** | **42.1 ±1.2** | **21.9 ±4.1** | **35.1 ±2.7** |
| *Controlled Comparisons — 9B Backbone* | | | | | | | |
| Qwen3.5-9B | 54.3 ±3.7 | 69.8 | 12.8 ±0.9 | 7.7 ±0.2 | 13.5 ±0.8 | 0.8 ±0.5 | 3.7 ±0.6 |
| + SFT | 72.8 ±2.2 | 81.9 | 37.6 ±0.9 | 34.9 ±1.0 | 51.6 ±0.9 | 40.9 ±1.4 | 48.0 ±1.0 |
| + GRPO | 73.3 ±0.9 | 81.9 | 31.6 ±1.5 | 38.2 ±1.0 | 52.0 ±1.1 | 40.5 ±1.4 | 51.1 ±1.1 |
| **+ SPACE (Ours, 9B)** | **78.2 ±1.0** | **86.2** | **40.5 ±2.7** | **45.6 ±1.3** | **56.4 ±1.5** | **42.2 ±1.8** | **54.6 ±1.7** |

<p align="center">
  <img src="assets/stability_4b.png" width="47%" alt="4B RL Stability"/>
  &emsp;
  <img src="assets/radar_difficulty.png" width="48%" alt="Performance by Task Difficulty"/>
</p>

---

## Release Roadmap

- [x] **[2026.12]** Release paper and technical appendix on [arXiv](https://arxiv.org/abs/2612.05569).
- [ ] Release **SPACE** online RL training framework (`verl` integration for progress-anchor credit assignment and online execution-aware action reweighting).
- [ ] Release the **844-task verifiable GUI RL training suite** across 52 applications with 1,064 executable intermediate state checks.
- [ ] Release **SPACE-4B** and **SPACE-9B** checkpoints and evaluation scripts across AndroidWorld, MobileWorld, MobileGym, and MobileGym++.

*Code, training data, and model weights are being prepared for public release. Star this repository to stay updated!*

---

## Citation

If you find **SPACE** useful in your research, please consider citing our work:

```bibtex
@misc{liu2026seeplanactaligning,
      title={See, Plan, Act: Aligning Task Progress and Action Execution in GUI Reinforcement Learning}, 
      author={Run Liu and Jiaxin Guo and Zhongwang Lun and Haosen Dong and Xuyi Yang and Chenxu Zhang and KaiKai Wang and Chen Yao and Xiaobin Hu},
      year={2026},
      eprint={2612.05569},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2612.05569}, 
}
```
