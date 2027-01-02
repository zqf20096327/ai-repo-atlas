# OpenRLHF/OpenRLHF

⭐ 10,254 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/OpenRLHF/OpenRLHF) · [官网](https://deepwiki.com/OpenRLHF/OpenRLHF) · 组织维护 · 中文 README

**基于 Ray + vLLM 的开源 RLHF 训练框架，供研究者训练对齐模型**

OpenRLHF 是基于 Ray + vLLM 分布式架构的 RLHF 训练框架，将 Actor、Reward、Reference、Critic 模型分离到不同 GPU 并支持 70B+ 参数模型训练。实现 PPO、REINFORCE++、GRPO、RLOO、DAPO 等算法，算法与单轮/多轮 agent 执行模式解耦，通过 token-in-token-out 统一管道执行。提供 SFT、DPO/IPO/cDPO、奖励模型训练脚本，支持 VLM、LoRA/QLoRA、MoE、多节点 SLURM 训练。依赖 DeepSpeed、HuggingFace Transformers 与 CUDA/NCCL 环境。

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

- Ray + vLLM 分布式架构，混合引擎共享 GPU 资源
- PPO/REINFORCE++/GRPO/RLOO/DAPO 等算法与执行模式解耦
- 单轮/多轮 agent RL 训练，异步管道（--train.async_enable）
- VLM RLHF、LoRA/QLoRA、MoE、RingAttention 长上下文支持

## 适用场景

- 对大语言模型做 PPO/GRPO 等 RLHF 对齐训练
- 训练带图像输入反馈的多轮 VLM agent
- 搭建自定义奖励函数或交互式环境的 RL 训练流程

## 场景标签

`强化学习` `微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L26: OpenRLHF is **the first** high-performance, production-ready open-source RLHF framework that combines **Ray + vLLM 
> L37: - 🚀 RL Algorithms - PPO, REINFORCE++, GRPO, RLOO
> L78: OpenRLHF leverages Ray for efficient distributed scheduling. It separates the Actor, Reward, Reference, and Critic 

## 星数曲线

```mermaid
xychart-beta
    title "OpenRLHF/OpenRLHF 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10190 --> 10258
    line [10195, 10199, 10202, 10203, 10204, 10208, 10213, 10217, 10219, 10223, 10225, 10227, 10229, 10230, 10231, 10234, 10235, 10238, 10239, 10243, 10242, 10241, 10251, 10253, 10253]
```

2026-12-03 10,195 → 2027-01-02 10,253（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7e4d5544d54b` · [字段定义](../../DATASET.md)*
