---
title: "PAIQoO: Network Requirements and Quality of Outcome for Physical AI"
seo_title: "PAIQoO: Network Needs of Physical AI | Sreevatsank Kadaveru"
description: "PAIQoO defines Quality of Outcome (QoO), the right network metric for Physical AI: QoO-aware sensing matches full-fidelity grasping with 97% less data."
group: physical-ai
order: 7
period: "2025 – present"
image: /images/research/paiqoo.webp
image_size: [1300, 689]
image_alt: "Multimodal sensor fusion at the edge: per-user sensor flows, flow-aware scheduling in the RAN, and a sensing model at the edge application"
badges: ["In progress"]
---
PAIQoO defines Quality of Outcome (QoO), which scores a network by whether a robot's physical task succeeds rather than by bitrate, as the right metric for optimizing networks for Physical AI applications. It quantifies how sensor fidelity, end-to-end latency, and radio conditions jointly determine QoO: higher-fidelity sensing helps only until the extra data delays the action, and a slightly sub-optimal action on time often beats a better one that arrives late. Targeted fidelity changes recover near-optimal QoO at only 1–1.5× the data of the lowest-fidelity stream: finer depth steps match full-fidelity grasp accuracy while sending 97% less data, and adding one full LiDAR scan per second cuts odometry drift by 89%.
