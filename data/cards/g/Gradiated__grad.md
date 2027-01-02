# Gradiated/grad

⭐ 1,759 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Gradiated/grad) · [官网](https://gradiated.com/docs/training) · 组织维护

**面向开发者的开源后训练栈：训练、评测并交付任务专用小模型**

`grad` 提供一套 CLI 与多语言 SDK（Python/TypeScript/Go/Rust），将生产 trace 数据经预定义 recipe（Router/SFT/Decision/Embedding 等）训练为 100M-27B 参数的任务专用模型，支持 LoRA 微调、超参数网格扫描、成本预估（--plan/--max-cost-usd）与部署或下载适配器权重本地服务。可本地运行 `grad ui`、自托管于 Kubernetes（依赖 Postgres+S3），或使用 Gradiated 托管服务。当前处于 beta 阶段，API、CLI 参数与 recipe 可能随版本变化。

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

- 预定义 recipe：RouterRecipe、DecisionModelRecipe、SFTRecipe、EmbeddingRecipe 等，含 coming soon 的 DPO/GRPO/Distill
- 支持多 seed 超参数网格扫描，--plan 离线预估成本，--wait 汇报跨 seed 均值与标准差
- 数据导入支持 .jsonl/.parquet、Hugging Face 及 Langfuse/LangSmith/Braintrust/PostHog 等 trace 源
- 训练产物可部署或下载 LoRA 权重，用 vLLM/SGLang 自行服务

## 适用场景

- 把生产环境 trace 数据训练成模型路由或安全分类器
- 用网格扫描做多 seed 超参数实验并控制预算上限
- 训练后下载 LoRA 适配器在自己的 GPU 上用 vLLM 服务
- 通过 Python SDK 在 CI 或后台任务中自动化训练流程

## 场景标签

`微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L24: `grad` is an open-source post-training stack for building task-specific models.
> L28: `grad` makes training and deploying these models easy. It does that by providing a CLI to manage training jobs, and

## 星数曲线

```mermaid
xychart-beta
    title "Gradiated/grad 星数(近 19 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 1925
    line [8, 9, 829, 1128, 1394, 1480, 1509, 1531, 1571, 1607, 1658, 1680, 1684, 1696, 1719, 1742, 1746, 1751, 1751]
```

2026-12-10 8 → 2027-01-02 1,751（+1,743）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `06828f554093` · [字段定义](../../DATASET.md)*
