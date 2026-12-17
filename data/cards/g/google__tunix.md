# google/tunix

⭐ 2,543 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/google/tunix) · 组织维护

**基于 JAX/TPU 的轻量 LLM 后训练库：SFT/RL/Agentic RL**

Tunix 是运行在加速器（TPU）上的 LLM 后训练库，属于 JAX 训练栈中的中间层，向下依托 Flax、Optax、Orbax 等基础组件，向上对接 MaxText、MaxDiffusion 等优化模型。功能覆盖监督微调（全量权重、PEFT、DPO、ORPO）、强化学习（PPO、GRPO、GSPO-Token、DAPO、Dr.GRPO、OPD）与 Agentic RL（多轮工具调用、异步 rollout、轨迹分组）。通过与 vLLM 的 TPU 原生集成完成 rollout，支持 Pathways 多主机分布式训练、检查点容错与 RL 监控分析。项目处于活跃开发早期。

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

- 覆盖 SFT、RL（PPO/GRPO/DAPO 等）与 Agentic RL 三类后训练方法
- 原生 vLLM on TPU 集成用于 rollout，MaxText 集成用于模型执行
- Pathways 多主机分布式训练可扩展至数千设备，含检查点与容错
- 支持 Gemma、Llama、Qwen 模型家族

## 适用场景

- 在 TPU 上对开源 LLM 做监督微调或偏好优化（DPO/ORPO）
- 用 GRPO/PPO 等算法做大规模 RL 后训练
- 训练多轮工具调用的 Agentic RL 智能体
- 用在线蒸馏（OPD）让学生模型从教师 rollout 学习

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: **Tunix (Tune-in-Accelerators)** is a unified library designed to streamline the
> L25: Tunix serves as a state-of-the-art post-training library within the JAX training
> L40: - **Reinforcement Learning (RL)**:

## 星数曲线

```mermaid
xychart-beta
    title "google/tunix 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2508 --> 2546
    line [2511, 2513, 2515, 2517, 2519, 2520, 2521, 2522, 2525, 2527, 2526, 2529, 2532, 2531, 2532, 2531, 2532, 2536, 2538, 2541, 2543, 2543]
```

2026-11-18 2,511 → 2026-12-17 2,543（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3f758738cbee` · [字段定义](../../DATASET.md)*
