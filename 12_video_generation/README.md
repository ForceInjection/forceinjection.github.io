# 视频生成模型（12_video_generation）

> 视频生成大模型的知识目录：以两篇综述为骨架（TMLR《Survey of Video Diffusion Models》93 页 +《Controllable Video Generation: A Survey》41 页），底座收敛于流匹配 DiT。领域月级迭代，条目均为快照口径（2026-12-09 起建）。

- 综述整理：[01-视频生成模型综述整理.md](01-视频生成模型综述整理.md)——两篇综述的地图式整理：范式演化（GAN/自回归→扩散→流匹配 DiT）、视频化三个新问题（时序一致/时空潜空间/数据算力）、VAE 演化线（2D 复用→混合→全 3D→因果）、实现与工程、可控性七类信号分类学；第六节给出综述缺口（视频 DiT 推理成本）作为本目录后续方向

## references/（综述原文 PDF）

- [01-video-diffusion-survey-tmlr-2504.16081.pdf](references/01-video-diffusion-survey-tmlr-2504.16081.pdf)：《Survey of Video Diffusion Models》（TMLR 2025-09，93 页，Waterloo，arXiv:2504.16081）
- [02-controllable-video-gen-survey-2507.16869.pdf](references/02-controllable-video-gen-survey-2507.16869.pdf)：《Controllable Video Generation: A Survey》（41 页，HKUST，arXiv:2507.16869）

## 相关目录

- [09_inference_system/kv_cache](../09_inference_system/kv_cache/)：视频 DiT 推理成本缺口（缓存复用/量化/并行）与 KV Cache 工程的同构视角
- [09_inference_system/minimax_m4](../09_inference_system/minimax_m4/)：MSA2 稀疏注意力（视频生成与理解共用的注意力底座）
