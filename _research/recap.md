---
title: "ReCaP: Resumable Code as Policy with On-Demand LLM Recovery"
seo_title: "ReCaP: Resumable Code as Policy | Sreevatsank Kadaveru"
description: "ReCaP runs robot tasks as compiled code and calls an LLM recovery agent only when a fault threatens the task, then resumes the code from its last valid phase."
group: physical-ai
order: 3
image: /images/research/recap.webp
image_size: [1600, 911]
image_alt: "ReCaP architecture: an offline skill-discovery loop builds task, monitor, and intervention skills; at runtime, resumable code runs in phases under a code monitor that summons an LLM recovery agent, which repairs the scene and hands control back"
figure: wide
badges: ["In review · IEEE RA-L"]
team: "with Ushasi Ghosh and Dinesh Bharadia"
links:
  - label: arXiv
    url: https://arxiv.org/abs/2612.17848
---
An LLM in a robot's control loop recovers well from unexpected faults, but it pays for inference on every routine step, so its cost grows with every repetition of a task. Compiled code-as-policy costs nothing at runtime but breaks when something unexpected happens mid-episode. ReCaP combines the two. Compiled code runs the task under a code monitor that also uses no tokens, and an LLM recovery agent is summoned only when a fault threatens the task. The agent diagnoses the fault, repairs the scene or adjusts exposed policy parameters, and hands control back, and the program resumes from the furthest phase that is still valid instead of restarting. This relies on three mechanisms: a coding standard that externalizes program state and gives every phase checked preconditions and postconditions, monitoring and recovery skills discovered offline, and an explicit instruction to hand control back. We evaluated ReCaP on roboSEUBench, a benchmark of 38 physically plausible single-event upsets across five simulators, and on a physical xArm7. Under upsets, ReCaP raises task success to 62%, compared with at most 47% for compiled code. On nominal episodes, it uses 11.5× fewer output tokens and 15.7× fewer input tokens than an LLM agent in the control loop.
