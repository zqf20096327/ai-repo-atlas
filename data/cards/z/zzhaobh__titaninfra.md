# zzhaobh/titaninfra

⭐ 28 · Python · BSD-3-Clause · 推送 2026-12-30 · [GitHub](https://github.com/zzhaobh/titaninfra) · 个人维护 · 中文 README

**基于 torchtitan 的 LLM 全流程训练框架：预训练/SFT/CPT/RL 一体**

TitanInfra 在 TorchTitan 之上构建的语言模型开发管线，覆盖预训练、继续预训练、监督微调与强化学习。通过 `titaninfra.config` 提供约 118 个公开配置类型，按任务组织为模型架构（含 MoE）、数据流（Grain 加载）、优化器（AdamW/Muon/DistMuon）、RL 目标（GRPO/PPO 系列及多种变体）、GPU 放置（colocated/disjoint）、检查点与监控等条目；支持 CPU 上 preflight 预检、vLLM 采样、Kimi-VL 与 Inkling 2 Mini 的训练入口。BSD 3-Clause 许可，要求 Python 3.12 与 PyTorch 2.16.0。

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

- 统一覆盖 pretrain/CPT/SFT/RL 四类训练任务
- titaninfra.config 提供 118 个公开配置类型，支持 CPU 预检
- RL 侧提供 GRPO/PPO 多种目标、环境与奖励配置
- Grain 数据加载与 GPU 放置（colocated/disjoint）管理

## 适用场景

- 训练或微调自定义大语言模型
- 对已有检查点做继续预训练或 SFT
- 搭建 GRPO/PPO 强化学习训练流程
- 提交作业前在 CPU 上检查 GPU 分配与配置合法性

## 场景标签

`微调` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L7: **One framework for pretraining, supervised fine-tuning, continued pretraining and reinforcement learning.**
> L9: TitanInfra uses TorchTitan to train language models on text, conversations and
> L13: **Start with the configuration reference.** Import every configuration type from `titaninfra.config`. Use completio

## 星数曲线

```mermaid
xychart-beta
    title "zzhaobh/titaninfra 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-10", "2027-01-02"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-12-07 27 → 2027-01-02 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0eedd5147779` · [字段定义](../../DATASET.md)*
