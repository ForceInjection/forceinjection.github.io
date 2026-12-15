# JEPA「已被解决」事件与开源审计：open_solved_jepa 深度分析

> **元信息**：分析对象为 GitHub 仓库 [vanwayplus/open_solved_jepa](https://github.com/vanwayplus/open_solved_jepa)（2026-12-14 创建，截至 2026-12-15 已 347★/55 fork，Python；同日追加 4 个 commit，新增 benchmarks/ 套件，见第七节）及其文档（README / [TECHNICAL_REPORT](https://github.com/vanwayplus/open_solved_jepa/blob/main/docs/TECHNICAL_REPORT.md) / [FAQ_CN](https://github.com/vanwayplus/open_solved_jepa/blob/main/docs/FAQ_CN.md)）。事件源头为 X 用户 [@DavidSunok47](https://x.com/DavidSunok47)（Junhan Sun，浙大 zju3dv，INTACT/SADL 作者）2026-12-13 的热帖。分析日期 2026-12-15。口径声明：审计方为第三方独立复现（非原作者官方发布），全部数字为审计者口径；复现可信度的核心证据是泄露图对拍（val_cos 0.738 vs 泄露值 0.73）。

## 一、事件：一句「I have completely solved JEPA」与 24 小时后的社区审计

2026-12-13，Junhan Sun 在 X 发帖宣称「我已彻底解决 JEPA。新纪元——多模态纪元——来了，我会开源」，配实验截图，病毒式传播（转述帖 [@HaoZhang623](https://x.com/HaoZhang623)），但**无论文、无代码**。次日凌晨，社区用户 vanwayplus 基于泄露截图与作者过往开源的 [zju3dv/SADL](https://github.com/zju3dv/SADL)、[zju3dv/INTACT-JEPA](https://github.com/zju3dv/INTACT-JEPA) 组件，发布了 [open_solved_jepa](https://github.com/vanwayplus/open_solved_jepa)：一个**独立复现 + 压力测试审计**，覆盖全部 40 个 LIBERO 3D 机械臂操作任务（360 场闭环 rollout）、180 组同图反义动作反转、外加 3 相机双臂换手与干扰物压力测试。

被复现的机制在泄露材料中名为 **Platonic INTACT**（`siglip_cka_delta_hybrid`）——「Tangent-Bundle Language Grounding for JEPA Action World Models」。

## 二、被复现的机制：为什么「把语言接上 JEPA」的 naive 姿势必然失败

JEPA 世界模型（LeCun 联合嵌入预测架构家族，概念见 [world-model-introduction](world-model-introduction.md) §2）在机器人操作上的现实问题是**给动作世界模型接语言指令**。直觉做法是把文本 embedding 与静态视觉特征 z_t 对齐——审计者先用冻结 SigLIP 证明了这条路为什么死：

- 反义指令（`open the drawer` vs `close the drawer`）在原始 SigLIP 空间的余弦相似度高达 **+0.953～+0.986**——95% 以上的 embedding 能量在静态名词上；
- 把每帧 z_t 拉向同一个静态句向量，产生两种失败：**轨迹内空间几何坍塌**（LIBERO-Object 掉到 6.7%）与**零动词反转敏感度**（正反动作的 motor chunk 余弦 +0.999，反转率 0%）。

Platonic INTACT 的解法分三层：

1. **视觉流形保持纯净**：物理表征流形 M_z 完全不碰文本——复用作者开源的 SADL（SIGReg 抗坍塌正则）+ ARPredictor + 4-slot `IntentActionActor`，用 stop-gradient `sg(z_t)` 阻断静态文本语义把 z_t 拉向名词空间；
2. **语言只对齐切空间位移 Δz**：Δz*t = z*{t+τ} − z_t ∈ T_z(M_z)，下一帧减当前帧**天然抵消静态背景**。作为潜空间矢量，Δz 有三个几何属性直接对应控制语义：方向 = 做什么、模长 = 多快、符号 = 正/反；
3. **SigLIP 正交分解 + 切丛态射**：把冻结 SigLIP 的句子向量 e(u) 分解为 761 维「物体/空间 locus」(I−Π*A)e(u) 与反对称「极性/速度 fiber」两个子空间，用 fiber-linear 态射 m̂_t = γ_tempo(u)·J*ψ(sg(z_t), e_locus(u))·v_dir(u) 把语言映射到 Δz 上，以 CKA + Cosine + Norm + Pairwise Delta 混合损失训练。

执行端用 INTACT 的 4-slot `IntentActionActor` G([z_t, m̂_t, z_t⊙m̂_t, A(a_{t−1})])：**免搜索**（无 CEM 采样）约 2 ms 直出 7-DoF 动作块——传统 world model 每步几百毫秒的 CEM 采样跟不上半空变化的机械臂。

## 三、实测判定：哪些成立、哪些是宣传

40 任务 360 场闭环 + 离线评估（160 held-out 轨迹）+ 180 组反义对的三模型对照（visual-goal oracle 无文本上限参照 / static align 失败对照 / platonic 被审计对象）：

| 判定         | 断言                                              | 数字                                                                                                                                                        |
| ------------ | ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **成立**     | 语言对齐 Δz 而非静态 z_t                          | 40 任务宏平均 **51.7%** vs 静态对齐 17.5%（**2.95×**）；LIBERO-Object **73.3%**（静态 6.7% 的 10.9×）；held-out val_cos **0.738**（泄露图 0.73）、CKA 0.723 |
| **成立**     | 像素级相同起始房间 → 3 句指令 3 条分歧轨迹        | L1 diff = 0.000，LIBERO-Goal 零捷径检索 R@1 = 100%                                                                                                          |
| **成立**     | 半空人手拽偏的实时视觉反射恢复                    | 零搜索 actor ~1.8 ms/步，28 场演示脏块场景 30% vs 干净 40%                                                                                                  |
| **部分成立** | 零样本对话式速度与动词反转                        | 未见副词调速 **4.39×**（2.04→8.95 cm/s）；反义反转 6 对中 5 对 53%–100%，**但 Open/Close 为 0%**                                                            |
| **过度宣传** | 「Solved JEPA / True Non-Black-Box Intelligence」 | 多子目标长程 LIBERO-10 仅 **16.7%**（与 visual oracle 持平）；桌面加两个同色干扰块后 **0.0%**                                                               |

对照表还有一个值得注意的细节：LIBERO-Goal（同房间认目标）上 visual-goal oracle 56.7% 高于纯文本的 53.3%——文本通路的差距主要在「需要看未来帧才能定义的目标」上，说明语言接地并未完全封顶。

## 四、三个结构性局限（复现者给出的硬边界）

1. **无记忆 Markov 瓶颈**：m̂*t 是 (z_t, a*{t−1}) 上的纯反应向量场，没有任务历史状态——「把 A 和 B 都放进篮子」这类多子目标指令在子目标 A 完成后即混叠；
2. **词法轴漂移**：零样本符号反转依赖冻结 SigLIP 里的线性动词极性轴，跨名词（`middle drawer`）的轴漂移使 Open/Close 反转崩到 0%，而其余 5 对反义词 53%–100%——编码器与雅可比 J_ψ 仍是标准神经黑箱；
3. **干净白桌伺服 ≠ 开放世界 grounding**：单任务双臂换手依赖 ~2 ms 纯视觉反射，没有预训练 VLM 的物体 grounding——两个相同红色干扰块上桌即 0%。

## 五、审计方法论：为什么这份复现可信

- **泄露图对拍**：独立复现的 held-out val_cos = 0.738 命中泄露截图的 0.73（CKA 峰值 0.784）——在官方未发布任何数据的情况下，复现结果与原始图的未公开细节吻合，是「复现到位」的最硬证据；
- **三模型对照隔离归因**：visual-goal oracle（无文本的性能上限）、static align（失败模式）、platonic（被审计对象）三臂设计，把「语言接 Δz」这一机制的贡献从视觉 oracle 的上限里剥离出来；
- **全链路公开**：40 任务 360 rollouts + 180 反义对 + 双臂压力测试的原始指标以 JSON 公开（results/），训练全部三种对照模型仅需单卡 ~18 分钟（2200 步）——审计结论本身可被第三方复跑。

## 六、谱系与事件模式

- **LeCun JEPA 家族**（I-JEPA/V-JEPA，表示学习）→ **动作世界模型**（机器人操作）：SADL 研究表征坍塌的「供需几何」（SIGReg 正则）→ INTACT 提出 search-free 世界模型与逆动力学动作头 → 宣称的 Platonic INTACT 在此之上加语言接地 → 社区审计验证「机制成立、宣称过度」。
- 事件模式对比：同为 2026-12 的模型发布，MiniMax MSA2 走「论文 + 官方博客 + 开源」的组合拳（见 [minimax_m4/msa2-overview](../../09_inference_system/minimax_m4/msa2-overview.md)），而「Solved JEPA」走「X 宣示 → 24 小时社区复现审计」的另一极——**审计文化把宣传周期从「等官方开源」压缩到「一天」**。

## 七、后续更新（2026-12-15）：benchmarks 套件、10-shot 反超与 VLA 基线坐标

审计仓在同日追加了 4 个 commit（06:19–06:33），新增独立的 `benchmarks/` JSON 套件与三块实质内容：

1. **规格-规格复刻表**（泄露原版 vs 复刻 V0）：参数 ~18M vs **15.29M 可训练**（推理激活 10.28M）；闭环延迟 ~2 ms/~500 Hz vs **1.83 ms eager（545 Hz）/ 0.48 ms（CUDA Graph）**；动作头澄清为**直接 import 官方 INTACT `IntentActionActor`**（zju3dv/SADL），非重实现。
2. **10-shot 反超 20-shot 的 BatchNorm1d 取证**：同 2,200 步预算下，10-shot（每任务 10 条演示）宏平均 **57.5%** 反超 20-shot（800 条演示）的 51.7%。checkpoint 级取证定位根因：40 任务异质性下，官方 SADL `BatchNorm1d` 投影器的 256 通道中有 1 个在 step 2000 附近（cosine LR 已衰减到 1.3e-5）`running_var` 尖峰 10 倍——eval 模式下这个静态离群方向把特征有效秩从 38.3 压到 **2.11**，Δz 信号能量被稀释 9.8 倍。修法：换 LayerNorm/RMSNorm（或 EMA 权重）并按数据量缩放步数。逐任务头对头其实 20-shot 以 11:10 领先（19 平），宏观反差含 120 rollouts 中 7 场的小样本摆动——取证的价值在于把「数据多反而差」归因到具体的 BN 通道失稳，而非「更多数据有害」。
3. **与已发表 VLA 基线的诚实坐标**（同 40 任务，paper 口径）：OpenVLA-OFT **97.1%**（7B，50-shot，~30 ms）、π0/π0.5 ~95.5%（~3B）、OpenVLA-7B 76.5%、Octo 75.1%、Diffusion Policy 71.6%——V0（15.29M、20-shot、1.83 ms）的 **51.7–57.5%** 远低于这条线。口径不对等（模型差两个数量级、演示 20 vs 50、延迟快 16–80 倍），不能直接判高下；但它把「Solved」宣称放进了坐标系：这条路线目前的位置是**轻量、快、少样本可用，离 VLA 前沿还有很长的距离**。

仓库热度同步上涨：214★ → **347★**（55 forks）。

## 八、对本仓读者的意义

## 参考与链接

- 仓库：[vanwayplus/open_solved_jepa](https://github.com/vanwayplus/open_solved_jepa) · [项目博客（GitHub Pages）](https://vanwayplus.github.io/open_solved_jepa/) · [TECHNICAL_REPORT.md](https://github.com/vanwayplus/open_solved_jepa/blob/main/docs/TECHNICAL_REPORT.md) · [FAQ_CN.md](https://github.com/vanwayplus/open_solved_jepa/blob/main/docs/FAQ_CN.md)
- 事件源头：[@DavidSunok47 原帖](https://x.com/DavidSunok47) · [@HaoZhang623 转述帖](https://x.com/HaoZhang623)
- 底层开源组件：[zju3dv/SADL](https://github.com/zju3dv/SADL)（arXiv:2611.21596）· [zju3dv/INTACT-JEPA](https://github.com/zju3dv/INTACT-JEPA)（INTACT: Isomorphic Intent-to-Action Learning for Search-Free World Models，arXiv:2607.26056）
- 本仓：[world-model-introduction](world-model-introduction.md)（JEPA 概念与谱系）
