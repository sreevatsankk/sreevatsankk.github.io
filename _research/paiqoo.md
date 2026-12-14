---
title: "PAIQoO: Network Requirements and Quality of Outcome for Physical AI"
seo_title: "PAIQoO: Network Needs of Physical AI | Sreevatsank Kadaveru"
description: "PAIQoO defines Quality of Outcome (QoO), a metric for network optimization in Physical AI, and shows QoO-aware sensing can cut bandwidth needs by 4.5–37×."
group: physical-ai
order: 7
period: "2025 – present"
image: /images/research/paiqoo.webp
image_size: [1300, 689]
image_alt: "Multimodal sensor fusion at the edge: per-user sensor flows, flow-aware scheduling in the RAN, and a sensing model at the edge application"
badges: ["In progress"]
---
PAIQoO defines Quality of Outcome (QoO), which scores a network by whether a robot's physical task succeeds rather than by bitrate, as the right metric for optimizing networks for Physical AI applications. It quantifies how sensor fidelity, end-to-end latency, and radio conditions jointly determine QoO: higher-fidelity sensing helps only until the extra data delays the action, and a slightly sub-optimal action on time often beats a better one that arrives late. QoO-aware sensing reaches the same task accuracy with 4.5–37× less bandwidth. For stereo depth, a cleaner codec preset at 240p matches a full-resolution stream that sends 4.5× more data; for grasping, finer depth steps match full-fidelity accuracy with 37× less data. Adding one full LiDAR scan per second also cuts odometry drift by 89%.
