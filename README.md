# Lixin Tu

I'm a master's student in Computer Science at Georgia Tech (OMSCS), and I hold an M.A. in Learning Sciences from the University of Iowa. Most of my work is evaluation: of robot learning policies in simulation, and of AI agents that teach students or act on their behalf. I also teach AMC 10 and AIME math.

[LinkedIn](https://www.linkedin.com/in/lixin-tu-94a283179/) · ltu35@gatech.edu

## Robot learning and evaluation

- **Agent-designed demonstration curricula for robot imitation learning** (2026). A research task for [OpenRSI](https://github.com/OpenRSI-Foundation/OpenRSI-Index): can an autonomous research agent improve ACT (LeRobot) on ALOHA sim insertion by choosing how 50 human demonstrations are sampled, filtered, weighted and phased, while the model, training code, compute budget and seeds stay fixed? Pinned, bit-reproducible training pipeline; paired 500-episode hidden evaluation (McNemar test); decision rules committed before each run. In the official run (November 2026, now under OpenRSI review), the agent's best curriculum beat uniform sampling by 3.1 points (17.2% vs. 14.1%), exactly at the pre-declared threshold. Code, results and run logs: [aloha-act-demo-curriculum](https://github.com/LixinTu/aloha-act-demo-curriculum).
- **PersonaRobotBench** (team project, private repository for now). A persona-aware robot benchmark in NVIDIA Isaac Sim with Unitree G1 humanoid tasks: the scene and the instruction stay the same, and the user's preferences change the correct layout or behaviour. My part (October–November 2026, 110+ commits): task packages and layout fixes for a block of the benchmark's tasks, scripted-expert checks of tasks 100–120 under CPU and physics seeds, and the sign-replay line: retargeting WLASL sign-language motions onto the Unitree G1 with Sharpa dexterous hands in Isaac Sim, with replay renderers, contact and penetration guards, and per-sign reports.
- [robosim-eval](https://github.com/LixinTu/robosim-eval): a reproducible evaluation harness for a Nav2-driven mobile robot in NVIDIA Isaac Sim 6.1: scene reset with ground-truth checks, goal dispatch, timeout and cancellation monitoring, recording, rule-based verdicts, batch re-runs with fault injection, HTML/JSON reports.
- **SO-101 arm with LeRobot**: teleoperation and demonstration collection for a persona-conditioned tabletop pick-and-place study (with collaborators; in progress, not yet public).

## AI for learning

- [LearnerAgentBench](https://github.com/LixinTu/LearnerAgentBench): a benchmark for agents that act on behalf of a student across sessions, events and authorization boundaries: 63 tasks, 100 counterfactual variants, and 38 deterministic verifiers with 107 negative cases. In the first baseline, a 7B open model fully succeeded on 3 of 756 runs.
- **PALE (Personal Agents' Last Exam)**, with MatrAIx: three task environments for the Learning & Research domain, covering mastery tracking with forgetting, feedback on student writing, and tutoring bookings. Each scenario has a twin that changes one record detail, to test whether an agent actually uses the user's records.
- **GlitchMind** (my startup): an AI math tutor that talks with students, writes on a whiteboard and keeps per-student learning state, backed by a LoRA-tuned Qwen model trained on human-approved tutor responses; and a multi-agent pipeline that turns AMC problems into Manim explanation videos, which we sell to Think Academy.
- **Design Intelligence Lab, Georgia Tech** (AI in education, including the Jill Watson virtual teaching assistant): research assistant from January 2027.
- Earlier learning-analytics work: [LogicMaster-AI](https://github.com/LixinTu/LogicMaster-AI) (adaptive GMAT Critical Reasoning practice with item response theory, deep knowledge tracing and retrieval), [OULAD student-success analytics](https://github.com/LixinTu/OULAD-Student-Success-Analytics-Platform), [EdNet learning analytics](https://github.com/LixinTu/EdNet-SaaS-Learning-Analytics).
- Learning sciences research at the University of Iowa on how K-12 teachers learn to teach outdoors ([ICLS 2024 paper](https://doi.org/10.22318/icls2024.227170)).
