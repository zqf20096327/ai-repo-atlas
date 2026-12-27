# Gradiated/grad

⭐ 1,719 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Gradiated/grad) · [官网](https://gradiated.com/docs/training) · 组织维护

**开发者的模型后训练流水线：用生产数据训练专用小模型**

grad 是一个开源后训练（post-training）工具栈，围绕 CLI 与多语言 SDK 构建：从 Hugging Face、本地 jsonl/parquet 或 Langfuse/Braintrust/PostHog 等轨迹源导入数据，按预设 recipe（SFT LoRA、Router、决策模型、Embedding 等）训练 100M–27B 参数的小模型，支持训练前估算成本、下载 LoRA 权重或部署，并提供 Trainer API 支持自定义训练循环与 GRPO 等 RL 方法。可本地运行、Kubernetes 自托管或使用托管服务。当前处于 beta，API 与 CLI 参数可能在版本间变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- CLI 管理训练任务，含 --plan 成本预估与免费额度计费
- 预设 recipe：SFT/DPO/GRPO/Router/DecisionModel/Embedding 等
- Trainer API 分离本地训练循环与云端 GPU 权重更新
- Python/TypeScript/Go/Rust 四种 SDK，支持下载 LoRA 适配器自部署

## 适用场景

- 把生产环境的 LLM 调用轨迹转成路由或分类小模型
- 用自有对话数据 LoRA 微调一个小模型并下载权重自部署
- 在不自建训练基础设施的情况下运行 RL 训练方法

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L24: `grad` is an open-source post-training stack for building task-specific models.
> L28: `grad` makes training and deploying these models easy. It does that by providing a CLI to manage training jobs, and
> L30: You can run it locally (`grad ui`), self-host on Kubernetes, or use Gradiated. You keep your data and own your mode

## 星数曲线

```mermaid
xychart-beta
    title "Gradiated/grad 星数(近 14 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 1864
    line [8, 9, 829, 1128, 1394, 1480, 1509, 1531, 1571, 1607, 1658, 1680, 1684, 1696]
```

2026-12-10 8 → 2026-12-27 1,696（+1,688）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `85712bece24f` · [字段定义](../../DATASET.md)*
