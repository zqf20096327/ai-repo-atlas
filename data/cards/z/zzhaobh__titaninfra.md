# zzhaobh/titaninfra

⭐ 28 · Python · BSD-3-Clause · 推送 2026-12-25 · [GitHub](https://github.com/zzhaobh/titaninfra) · 个人维护 · 中文 README

**基于 TorchTitan 的大模型全流程训练框架：预训练到 RL**

TitanInfra 是一个构建在 TorchTitan 之上的语言模型开发流水线，覆盖预训练、继续预训练、监督微调与强化学习四类任务。核心机制是通过 `titaninfra.config` 暴露约 103 个配置类型，按任务组织：模型与 MoE、数据流（Grain streaming/full_preload）、优化器与调度器、RL 环境/奖励/rollout；提供 CPU 上的 preflight 检查与 `plan.explain` 启动前校验，支持 FSDP、序列并行、流水线并行、DeepEP 等后端。要求 Python 3.12 与 PyTorch，BSD 3-Clause 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一框架覆盖预训练、CPT、SFT 与强化学习（GRPO/PPO 等目标）
- 103 个公开配置类型，支持 CPU 上 preflight 检查 GPU 分配
- RL 支持协同/分离 GPU 布局、多轮上下文压缩与外部 LLM 评分
- 可选 DeepEP v2、序列并行、流水线并行与 CPU offload

## 适用场景

- 在多节点 GPU 集群上训练或微调大模型
- 为 RL 训练配置环境、奖励与 rollout 策略
- 提交作业前在 CPU 上验证节点数与显存规划

## 场景标签

`模型训练` `微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L7: **One framework for pretraining, supervised fine-tuning, continued pretraining and reinforcement learning.**
> L9: TitanInfra uses TorchTitan to train language models on text, conversations and
> L13: **Start with the configuration reference.** Import every configuration type from `titaninfra.config`. Type `from ti

## 星数曲线

```mermaid
xychart-beta
    title "zzhaobh/titaninfra 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-26"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-12-07 27 → 2026-12-26 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `34c154a34e6c` · [字段定义](../../DATASET.md)*
