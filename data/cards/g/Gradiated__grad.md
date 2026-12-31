# Gradiated/grad

⭐ 1,746 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Gradiated/grad) · [官网](https://gradiated.com/docs/training) · 组织维护

**开发者后训练工具链：把生产数据训练成小型专用模型**

面向开发者的开源 post-training 工具链：通过 CLI 管理 LoRA 微调任务，提供路由器、决策模型、SFT、嵌入等预定义 recipe，支持从 Hugging Face、Langfuse、Braintrust、PostHog 等来源导入数据。训练前可预估成本，产物可部署到托管服务或下载 LoRA 权重用 vLLM/SGLang 自行推理。另提供 Python/TypeScript/Go/Rust 四种 SDK 和 Trainer API 自定义训练循环（GRPO、DAPO、GKD 等方法）。可本地运行、Kubernetes 自托管或使用 Gradiated 云服务；产品处于 Beta，API 可能变动。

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

- CLI 管理训练任务并支持 --plan 预估成本
- 预定义 recipe：Router、Decision、SFT、Embedding 等 8 种
- 四语言 SDK 与 Trainer API 自定义训练循环
- 训练产物可下载 LoRA 权重用 vLLM/SGLang 自托管推理

## 适用场景

- 把生产环境 trace 数据训练成路由或分类小模型
- 用低成本的专用小模型替代大模型跑线上高频任务
- 在 CI 中用 SDK 自动化模型训练流程

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L24: `grad` is an open-source post-training stack for building task-specific models.
> L28: `grad` makes training and deploying these models easy. It does that by providing a CLI to manage training jobs, and
> L30: You can run it locally (`grad ui`), self-host on Kubernetes, or use Gradiated. You keep your data and own your mode

## 星数曲线

```mermaid
xychart-beta
    title "Gradiated/grad 星数(近 17 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 1919
    line [8, 9, 829, 1128, 1394, 1480, 1509, 1531, 1571, 1607, 1658, 1680, 1684, 1696, 1719, 1742, 1746]
```

2026-12-10 8 → 2026-12-31 1,746（+1,738）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `9c2680aaae13` · [字段定义](../../DATASET.md)*
