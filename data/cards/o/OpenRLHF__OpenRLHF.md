# OpenRLHF/OpenRLHF

⭐ 10,251 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/OpenRLHF/OpenRLHF) · [官网](https://deepwiki.com/OpenRLHF/OpenRLHF) · 组织维护 · 中文 README

**基于 Ray+vLLM 的开源 RLHF 训练框架**

面向 LLM/VLM 对齐训练的 RLHF 框架，基于 Ray+vLLM 分布式架构，将 Actor/Reward/Reference/Critic 模型分置于不同 GPU，支持 70B+ 参数模型。以统一的 token-in-token-out agent 执行管线组织训练，RL 算法（PPO、REINFORCE++、GRPO、RLOO 等）与执行模式解耦，支持单轮/多轮 agent、SFT、DPO、奖励模型训练、VLM 图像输入、异步 RL、LoRA/QLoRA、MoE 与 SLURM 多节点训练。供研究者在多 GPU 环境训练与对齐模型。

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

- Ray+vLLM+DeepSpeed 分布式架构，混合引擎调度共享 GPU 资源
- RL 算法与 agent 执行模式解耦，含单轮/多轮两种模式
- 支持 VLM 多轮 RL、自定义奖励函数与 OpenAI 兼容 server executor
- 提供 PPO/REINFORCE++/GRPO/RLOO/FlashREINFORCE/REINFORCE-K 等算法配置

## 适用场景

- 对 LLM 做 PPO/GRPO/REINFORCE++ 等强化学习对齐训练
- 训练带图像输入的多模态模型的 RLHF
- 多轮 agent 任务的强化学习训练（含环境反馈）
- SLURM 集群上的多节点大规模 RL 训练

## 场景标签

`强化学习` `微调` · 领域:训练与推理

## 证据(README 行号)

> L26: OpenRLHF is **the first** high-performance, production-ready open-source RLHF framework that combines **Ray + vLLM 
> L78: OpenRLHF leverages Ray for efficient distributed scheduling. It separates the Actor, Reward, Reference, and Critic 
> L134: OpenRLHF implements **PPO, REINFORCE++, REINFORCE++-baseline, GRPO, RLOO** with advanced optimization tricks inspi

## 星数曲线

```mermaid
xychart-beta
    title "OpenRLHF/OpenRLHF 星数(近 25 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 10184 --> 10257
    line [10190, 10192, 10195, 10199, 10202, 10203, 10204, 10208, 10213, 10217, 10219, 10223, 10225, 10227, 10229, 10230, 10231, 10234, 10235, 10238, 10239, 10243, 10242, 10241, 10251]
```

2026-12-01 10,190 → 2026-12-31 10,251（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1939ab6cbd0f` · [字段定义](../../DATASET.md)*
