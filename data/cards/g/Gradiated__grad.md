# Gradiated/grad

⭐ 1,680 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Gradiated/grad) · [官网](https://gradiated.com/docs/training) · 组织维护

**开发者的开源后训练栈：把生产数据训练成任务专用小模型**

grad 是面向开发者的开源后训练（post-training）工具链：通过 CLI 管理训练任务，提供 Router/Decision/SFT/Embedding 等配方，把生产 trace（Langfuse/LangSmith/Braintrust/PostHog）或 .jsonl/Hugging Face 数据转成 100M-27B 的任务专用小模型，并支持部署或下载 LoRA 权重自行服务。支持本地 `grad ui`、Kubernetes 自托管或 Gradiated 云，数据与模型归用户所有。提供 Python/TypeScript/Go/Rust SDK 及 Trainer API 自定义训练循环。当前处于 Beta，API 与 CLI 参数可能变动。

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

- 预定义训练配方：Router、DecisionModel、SFT、Embedding 等（DPO/GRPO 等标注 coming soon）
- Trainer API 支持自定义训练循环，已实现 GRPO、DAPO、GKD、SDFT 等方法
- 支持本地、Kubernetes 自托管与云端三种运行方式
- 提供 Python/TypeScript/Go/Rust 四种 SDK

## 适用场景

- 把生产调用 trace 转成模型路由器以降低成本
- 为分类/决策类场景微调小型专用模型
- 下载 LoRA 权重在自己的 GPU 上用 vLLM/SGLang 服务
- 用 SDK 在 CI 中自动化训练流程

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L24: `grad` is an open-source post-training stack for building task-specific models.
> L28: `grad` makes training and deploying these models easy. It does that by providing a CLI to manage training jobs, and
> L30: You can run it locally (`grad ui`), self-host on Kubernetes, or use Gradiated. You keep your data and own your mode

## 星数曲线

```mermaid
xychart-beta
    title "Gradiated/grad 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 0 --> 1847
    line [8, 9, 829, 1128, 1394, 1480, 1509, 1531, 1571, 1607, 1658, 1680]
```

2026-12-10 8 → 2026-12-25 1,680（+1,672）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a203a3c5fdf7` · [字段定义](../../DATASET.md)*
