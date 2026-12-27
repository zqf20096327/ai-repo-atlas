# zzhaobh/titaninfra

⭐ 28 · Python · BSD-3-Clause · 推送 2026-12-25 · [GitHub](https://github.com/zzhaobh/titaninfra) · 组织维护 · 中文 README

**基于 torchtitan 的 LLM 全流程训练框架：预训练/SFT/CPT/RL 一体**

TitanInfra 使用 TorchTitan 在文本、对话与 rollout 数据上训练语言模型，覆盖预训练、监督微调、继续预训练与强化学习四类任务。通过 `titaninfra.config` 提供 104 个公开配置类型，按任务组织：模型架构与 MoE、数据流与打包、优化器（AdamW/Muon/DistMuon）、调度器、GRPO/PPO 等强化学习目标、GPU 布局与检查点。支持在 CPU 上用 `preflight` 检查配置后再启动 GPU 任务，README 含配置参考、数据加载模式与性能设置说明。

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

- 覆盖 pretrain、CPT、SFT、RL（GRPO/PPO 及多个变体）的训练流水线
- 104 个类型化配置项，可在 CPU 上预检配置再启动 GPU 任务
- 流式（Grain）与全量预加载两种数据加载模式，RL 由 rollout 直接供批
- 支持 DeepEP v2、序列并行、流水线并行与 CPU offload 等性能选项

## 适用场景

- 对自研大模型执行预训练或继续预训练
- 在多节点 GPU 集群上运行 GRPO/PPO 强化学习训练
- 为 Mini/Inkling 2 等布局配置 MoE 与分布式 Muon 优化器
- 在提交作业前用 preflight 验证 GPU 分配与并行度

## 场景标签

`模型训练` `微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L7: **One framework for pretraining, supervised fine-tuning, continued pretraining and reinforcement learning.**
> L9: TitanInfra uses TorchTitan to train language models on text, conversations and
> L13: **Start with the configuration reference.** Import every configuration type from `titaninfra.config`. Use completio

## 星数曲线

```mermaid
xychart-beta
    title "zzhaobh/titaninfra 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-27"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-12-07 27 → 2026-12-27 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `655c773a58b6` · [字段定义](../../DATASET.md)*
