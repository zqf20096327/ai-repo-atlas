# zzhaobh/titaninfra

⭐ 28 · Python · BSD-3-Clause · 推送 2026-12-30 · [GitHub](https://github.com/zzhaobh/titaninfra) · 个人维护 · 中文 README

**基于 torchtitan 的大模型全流程训练框架：预训练/SFT/CPT/RL 一体**

TitanInfra 基于 TorchTitan 构建的语言模型训练框架，覆盖预训练、监督微调、继续预训练与强化学习四类任务。配置体系集中在 `titaninfra.config`（114 个公开名称），按任务给出 ModelConfig、TrainConfig、StreamConfig、RLConfig 等类型；数据加载支持 Grain 流式与全量预加载两种模式；RL 部分提供 GRPO/PPO/DAPO 等目标、环境与奖励配置及 GPU 放置（colocated/disjoint）。可在 CPU 上用 preflight 检查配置与 GPU 分配后再启动。要求 Python 3.12 与 PyTorch 2.16.0，BSD 3-Clause 许可。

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

- 统一配置入口 titaninfra.config，覆盖训练/数据/监控/RL 全部字段
- 支持 GRPO、DAPO、PPO 等多种 RL 目标与 colocated/disjoint GPU 放置
- 数据加载支持 Grain streaming（默认）与 full_preload 两种模式
- CPU 端 preflight 可在启动前检查集群分配与配置约束

## 适用场景

- 对大模型执行预训练、继续预训练或监督微调
- 搭建带环境与奖励的 GRPO/PPO 强化学习训练流程
- 提交训练作业前在 CPU 上校验 GPU 分配与批次规划

## 场景标签

`模型训练` `微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L7: **One framework for pretraining, supervised fine-tuning, continued pretraining and reinforcement learning.**
> L9: TitanInfra uses TorchTitan to train language models on text, conversations and
> L27: |Sampling, rewards and policy updates|`RLConfig`, `RolloutConfig`, `GRPOConfig`, `PPOConfig`|

## 星数曲线

```mermaid
xychart-beta
    title "zzhaobh/titaninfra 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-10", "2027-01-01"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-12-07 27 → 2027-01-01 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `462f90b25bb8` · [字段定义](../../DATASET.md)*
