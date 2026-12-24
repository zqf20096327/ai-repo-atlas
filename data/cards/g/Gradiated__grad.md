# Gradiated/grad

⭐ 1,658 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Gradiated/grad) · [官网](https://gradiated.com/docs/training) · 组织维护

**面向开发者的开源后训练栈：训练/评估/部署任务专用小模型**

grad 是开源后训练栈，通过 CLI 管理 LoRA 微调、路由器、决策模型、嵌入编码器等训练任务，并提供 SFT/Router/Embedding 等 recipe 以及 GRPO、DAPO、GKD 等 Trainer API 训练方法。数据可从 .jsonl/.parquet、Hugging Face 或 Langfuse、LangSmith、Braintrust、PostHog 等trace 来源导入。支持本地运行（grad ui）、Kubernetes 自托管或使用托管服务，训练后可部署或下载 LoRA 权重用 vLLM/SGLang 自行推理。当前处于 Beta，API 与 CLI 可能变动；多语言 SDK 覆盖 Python/TypeScript/Go/Rust。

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

- CLI 管理训练任务，--plan 可预估配置与成本
- 8 种 recipe（SFT/Router/Decision/Embedding 等，部分标注 coming soon）
- Trainer API 支持自定义训练循环与 GRPO/DAPO/GKD 等方法
- Python/TypeScript/Go/Rust 四种 SDK，支持本地/K8s 自托管

## 适用场景

- 把生产 trace 数据转成路由器或安全分类小模型
- 对开源模型做 LoRA 微调并下载权重自行部署
- 在 CI 中用 SDK 自动化训练流程

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L24: `grad` is an open-source post-training stack for building task-specific models.
> L28: `grad` makes training and deploying these models easy. It does that by providing a CLI to manage training jobs, and
> L30: You can run it locally (`grad ui`), self-host on Kubernetes, or use Gradiated. You keep your data and own your mode

## 星数曲线

```mermaid
xychart-beta
    title "Gradiated/grad 星数(近 11 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 1823
    line [8, 9, 829, 1128, 1394, 1480, 1509, 1531, 1571, 1607, 1658]
```

2026-12-10 8 → 2026-12-24 1,658（+1,650）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `d64c4115485c` · [字段定义](../../DATASET.md)*
