# OpenRLHF/OpenRLHF

⭐ 10,239 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/OpenRLHF/OpenRLHF) · [官网](https://openrlhf.readthedocs.io/) · 组织维护 · 中文 README

**基于 Ray+vLLM 的开源 RLHF 训练框架**

面向大模型与视觉语言模型的后训练框架，提供 RLHF 全流程：SFT、奖励模型训练、DPO 系列与 PPO/REINFORCE++/GRPO/RLOO 等 RL 算法。架构上以 Ray 做分布式调度，vLLM 承担采样生成，DeepSpeed ZeRO-3 做显存优化，支持 70B+ 参数模型、异步 agentic RL、单轮/多轮 agent 执行模式与多节点 SLURM 训练。以 Python 包与训练脚本形式分发，提供中/日/英多语言文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ray+vLLM 分布式架构，Actor/Reward/Reference/Critic 模型分离部署于多 GPU
- 统一 agent 执行范式：token-in-token-out，单轮/多轮模式与 RL 算法解耦
- 支持 VLM RLHF、LoRA/QLoRA、MoE、RingAttention 长上下文与样本打包
- 提供异步 RL 管线与 OpenAI 兼容的本地 agent server 示例

## 适用场景

- 对 LLM 做人类反馈强化学习（PPO/REINFORCE++/GRPO 等）后训练
- 训练带图像输入的视觉语言模型（VLM）
- 构建多轮交互环境的 agentic RL 训练管线
- 教学场景中作为 RLHF 框架案例（如 CMU 课程）

## 场景标签

`强化学习` `微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L26: OpenRLHF is **the first** high-performance, production-ready open-source RLHF framework that combines **Ray + vLLM 
> L37: - 🚀 RL Algorithms - PPO, REINFORCE++, GRPO, RLOO
> L155: OpenRLHF provides a complete RLHF pipeline with agent-based flexibility:

## 星数曲线

```mermaid
xychart-beta
    title "OpenRLHF/OpenRLHF 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 10177 --> 10244
    line [10182, 10183, 10185, 10188, 10190, 10192, 10195, 10199, 10202, 10203, 10204, 10208, 10213, 10217, 10219, 10223, 10225, 10227, 10229, 10230, 10231, 10234, 10235, 10238, 10239]
```

2026-11-26 10,182 → 2026-12-25 10,239（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2197c622af91` · [字段定义](../../DATASET.md)*
