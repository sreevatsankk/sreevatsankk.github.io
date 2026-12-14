---
title: "ElasticAgent: Distributing Agentic Robotics Workflows Across the Edge–Device Continuum"
seo_title: "ElasticAgent: Robot–Edge Offloading | Sreevatsank Kadaveru"
description: "ElasticAgent is a middleware and online optimizer that runs each robot tool onboard or on an edge GPU as task-phase deadlines and network conditions change."
group: physical-ai
order: 2
image: /images/research/elasticagent.webp
image_size: [1600, 559]
image_alt: "A home robot task in four phases (scan and grasp, pour, carry across rooms, and hand over), its latency budget over time, and where detection, segmentation, depth, and grasping run in each phase"
figure: wide
badges: ["In review · ACM CoNEXT 2027"]
team: "with Ushasi Ghosh and Dinesh Bharadia"
---
Agentic robots complete multi-step tasks by calling System 1 tools for perception, mapping, and grasping, which sit between a slow System 2 planner and local System 0 motor control. Running every tool onboard drains the battery and causes thermal throttling, while offloading to an edge GPU pays off only when network and queueing delays fit the task's deadline. That deadline changes within a single task: from several seconds while the robot is at rest to tens of milliseconds at a doorway with a person passing. We profiled 51 robotic tools on edge GPUs and embedded boards and modeled how reaction budgets shift across the phases of navigation, pouring, and handover tasks. ElasticAgent is a middleware and online optimizer built on these profiles. The task declares its current phase, and for each tool call the runtime selects the host, the model variant, and the input fidelity. Stateless tools adapt on every call, while stateful tools such as SLAM and 3D mapping move only when the link is stable long enough to justify transferring their state. Compared with reactive migration, this reduces onboard compute by 31% and deadline misses by 82%. A live pouring task on an xArm7 over Wi-Fi shows perception and control reaching their tightest deadlines at different moments.
