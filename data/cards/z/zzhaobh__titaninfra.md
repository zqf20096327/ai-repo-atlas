# zzhaobh/titaninfra

⭐ 28 · Python · BSD-3-Clause · 推送 2026-12-19 · [GitHub](https://github.com/zzhaobh/titaninfra) · 组织维护 · 中文 README

**基于 TorchTitan 的大模型全流程训练框架：预训练/SFT/CPT/RL 一体**

以 TorchTitan 为分布式运行时的大模型开发框架，统一预训练、SFT、CPT 与 RL 训练流程，各阶段共享模型定义、分布式策略与 DCP 检查点格式。提供 Grain 弹性数据流调度、packing/混比、MoE 健康监测、参数与 MFU 统计，以及原生 RL 模块（GRPO、无 critic PPO、actor-critic PPO、多回合 rollout）。以 Python 包形式从源码安装，需要 Python 3.12 与 PyTorch 2.16.0，训练依赖多 GPU 环境。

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

- 一个运行时贯通 Pretrain → SFT → RL，DCP 检查点跨阶段衔接
- 原生 RL 模块：GRPO、无 critic PPO、actor-critic PPO 与多回合工具环境
- Grain 弹性数据流：proportion/repeat/choose 混比、packing 与确定性恢复
- vLLM rollout 后端配合 NCCL 权重广播与同卡睡眠复用

## 适用场景

- 从零预训练或继续预训练大语言模型
- 用统一配置跑 SFT/CPT 后训练流水线
- 在多 GPU 上做 GRPO/PPO 强化学习训练
- 在 DCP 与 Hugging Face 格式间转换检查点

## 场景标签

`模型训练` `强化学习` `微调` · 领域:训练与推理

## 证据(README 行号)

> L7: **A full-stack LM development framework built around elastic data streams.**
> L9: We built TitanInfra to make large-model training data easier to compose, scale, and resume. We build on TorchTitan a
> L30: ## One model, one runtime: the full Pretrain → SFT → RL lifecycle

## 星数曲线

```mermaid
xychart-beta
    title "zzhaobh/titaninfra 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-21"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-12-07 27 → 2026-12-21 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `d51ffdffacf4` · [字段定义](../../DATASET.md)*
