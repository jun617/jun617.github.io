---
title: "AR Air Conditioner Pose Refinement on Meta Quest 3"
excerpt: "<img src='/images/portfolio1_5x3.png'>"
collection: portfolio
---

Implemented an end-to-end system to enable real-time 6DoF tracking in an AR environment.

The system consists of:
- HMD side (Unity / Meta Quest 3) for capturing input and visualizing results
  - developed independently
- Server side (Python-based 6DoF tracking module) for pose estimation
  - adapted from Deep Active Contours for Real-Time 6DoF Object Pose Tracking (ICCV 2023), https://github.com/WangLongZJU/DeepAC

I was responsible for integrating both components via TCP/IP communication and adapting an existing tracking pipeline for this system.

- HMD (Unity / Meta Quest 3)
  - Github repo: [https://github.com/jun617/AC_6DoF_Refinement_MetaQuest3](https://github.com/jun617/AC_6DoF_Refinement_MetaQuest3)

- Server (Python-based 6DoF tracking module)
  - Github repo: [https://github.com/jun617/DeepAC_withC2W](https://github.com/jun617/DeepAC_withC2W)