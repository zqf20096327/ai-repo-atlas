# Gradiated/grad

⭐ 1,719 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Gradiated/grad) · [官网](https://gradiated.com/docs/training) · 组织维护

**开发者用后训练栈：把生产数据训练成任务专用小模型**

开源后训练（post-training）工具栈，提供 CLI 与 Python/TypeScript/Go/Rust SDK 管理训练任务：导入 Hugging Face 数据集或 Langfuse/LangSmith/Braintrust/PostHog 等生产 trace，套用 SFT、Router、DecisionModel、Embedding 等预置 recipe，训练 100M-27B 参数的 LoRA 小模型，支持成本预估（--plan）、部署或下载适配器权重自行 serve。可本地运行（grad ui）、Kubernetes 自托管或使用托管服务；README 声明处于 beta，API、CLI 参数与 recipe 可能随版本变动。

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

- 预置训练 recipe：RouterRecipe、DecisionModelRecipe、SFTRecipe、EmbeddingRecipe 等，含成本预估（--plan）
- 四语言 SDK（Python/TypeScript/Go/Rust）可自动化训练并在 CI 运行
- Trainer API 支持自定义训练循环与 GRPO/DAPO/GKD/SDFT 等 RL 方法
- 支持下载 LoRA 权重用 vLLM/SGLang 自行部署，数据与模型归用户所有

## 适用场景

- 把生产日志 trace 训练成低成本的路由或决策小模型
- 对 0.8B 级 Qwen 模型做 SFT 微调并在线观察 loss 曲线
- 在 Kubernetes 集群自托管训练服务，或本地运行训练 UI
- 用 Trainer API 在自有算力上跑自定义 RL 训练循环

## 场景标签

`微调` `强化学习` `MLOps` · 领域:训练与推理

## 证据(README 行号)

> L24: `grad` is an open-source post-training stack for building task-specific models.
> L28: `grad` makes training and deploying these models easy. It does that by providing a CLI to manage training jobs, and
> L30: You can run it locally (`grad ui`), self-host on Kubernetes, or use Gradiated. You keep your data and own your mode

## 星数曲线

```mermaid
xychart-beta
    title "Gradiated/grad 星数(近 16 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 1890
    line [8, 9, 829, 1128, 1394, 1480, 1509, 1531, 1571, 1607, 1658, 1680, 1684, 1696, 1719, 1719]
```

2026-12-10 8 → 2026-12-29 1,719（+1,711）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `8345b338e5bc` · [字段定义](../../DATASET.md)*
