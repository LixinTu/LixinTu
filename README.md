# Lixin Tu

Robotics engineer and researcher working on robot learning and simulation-based evaluation.
[LinkedIn](https://www.linkedin.com/in/lixin-tu-94a283179/) · ltu35@gatech.edu

## Current work

- **Agent-designed demonstration curricula for robot imitation learning** (2026, in progress). A research task for [OpenRSI](https://github.com/OpenRSI-Foundation/OpenRSI-Index): can an autonomous research agent improve ACT (LeRobot) on ALOHA sim insertion by choosing how 50 human demonstrations are sampled, filtered, weighted and phased, while the model, training code, compute budget and seeds stay fixed? Pinned, bit-reproducible training pipeline; paired 500-episode hidden evaluation (McNemar test); decision rules committed before each run; about 90 GPU-hours of baseline measurements so far. Reference implementation to be published once the baseline protocol is settled.
- **PersonaRobotBench** (team project, private repository for now). A persona-aware robot benchmark in NVIDIA Isaac Sim with Unitree G1 humanoid tasks: the scene and the instruction stay the same, and the user's preferences change the correct layout or behaviour. My part (October–November 2026, 110+ commits): task packages and layout fixes for a block of the benchmark's tasks, scripted-expert checks of tasks 100–120 under CPU and physics seeds, and the sign-replay line: retargeting WLASL sign-language motions onto the Unitree G1 with Sharpa dexterous hands in Isaac Sim, with replay renderers, contact and penetration guards, and per-sign reports.

## Simulation and evaluation tooling

- [robosim-eval](https://github.com/LixinTu/robosim-eval): a reproducible evaluation harness for a Nav2-driven mobile robot in NVIDIA Isaac Sim 6.1: scene reset with ground-truth checks, goal dispatch, timeout and cancellation monitoring, recording, rule-based verdicts, batch re-runs with fault injection, HTML/JSON reports.

## Hardware

- SO-101 low-cost arm with LeRobot: teleoperation and demonstration collection for a persona-conditioned tabletop pick-and-place study (with collaborators; in progress, not yet public).

## Other projects

- Learning-analytics and education-data work: [LogicMaster-AI](https://github.com/LixinTu/LogicMaster-AI), [OULAD student-success analytics](https://github.com/LixinTu/OULAD-Student-Success-Analytics-Platform), [EdNet learning analytics](https://github.com/LixinTu/EdNet-SaaS-Learning-Analytics).
