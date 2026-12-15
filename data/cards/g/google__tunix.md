# google/tunix

⭐ 2,541 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/google/tunix) · 组织维护

**面向加速器的轻量 LLM 后训练库（SFT/RL/Agentic RL）**

Tunix 是 Google 发布的 JAX 生态后训练库，定位为 Flax/Optax/Orbax 等基础工具与 MaxText 等优化模型之间的中间层，基于 XLA/JAX 基础设施运行。功能覆盖全量权重与 PEFT 微调、DPO/ORPO 对齐、PPO/GRPO/GSPO/DAPO/Dr.GRPO 等强化学习算法，以及多轮工具调用的 Agentic RL（含异步 rollout 与轨迹分组）。通过原生 vLLM/TPU 集成做高性能 rollout，支持 Pathways 多主机分布式训练、断点容错与 XProf 性能剖析。README 自述处于早期开发阶段，贡献流程仍在完善。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- SFT（全量/PEFT）、DPO/ORPO 与多种 RL 算法（PPO/GRPO/GSPO/DAPO/Dr.GRPO/OPD）
- Agentic RL：多轮工具调用、异步 rollout、轨迹批处理与分组
- 原生 vLLM on TPU 集成 rollout，Pathways 多主机分布式扩展至数千设备
- 基于 JAX，与 Flax NNX、MaxText 集成，支持 Gemma/Llama/Qwen 系列

## 适用场景

- 在 TPU/GPU 加速器上对 Gemma、Llama、Qwen 模型做监督微调
- 运行 GRPO/PPO 等强化学习后训练流程
- 做多轮工具调用的 Agentic RL 训练与异步轨迹采集
- 借助 Pathways 在数千设备规模上做分布式训练

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L12: Tunix leverages the power of JAX for accelerated computation and seamless
> L25: Tunix serves as a state-of-the-art post-training library within the JAX training
> L40: - **Reinforcement Learning (RL)**:

## 星数曲线

```mermaid
xychart-beta
    title "google/tunix 星数(近 21 点)"
    x-axis ["2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 2508 --> 2544
    line [2511, 2513, 2515, 2517, 2519, 2520, 2521, 2522, 2525, 2527, 2526, 2529, 2532, 2531, 2532, 2531, 2532, 2536, 2538, 2541, 2541]
```

2026-11-16 2,511 → 2026-12-15 2,541（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `019ad7db4cea` · [字段定义](../../DATASET.md)*
