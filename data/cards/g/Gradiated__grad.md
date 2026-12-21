# Gradiated/grad

⭐ 1,531 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Gradiated/grad) · [官网](https://gradiated.com/docs/training) · 组织维护

**开发者的开源后训练栈：训练、评估、部署任务专用小模型**

`grad` 提供面向任务小模型（100M-27B）的后训练工具链：CLI 管理训练任务，Recipes（SFT/Router/DecisionModel/DPO/GRPO 等）将生产数据转为模型，另提供 Python/TypeScript/Go/Rust 四种 SDK。数据可从 jsonl/parquet、Hugging Face 或 Langfuse、LangSmith、Braintrust、PostHog 等导入。运行方式包括本地（`grad local`）、Kubernetes 自托管（需 Postgres+S3）或使用 Gradiated 云。产物为 LoRA 适配器，可导出 merged_hf/gguf/ollama 格式或用 vLLM/SGLang 自行服务。当前处于 Beta，API 可能变动。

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

- CLI + Recipes 覆盖路由、决策模型、SFT 微调与多种 RL 方法（GRPO/DAPO/Dr. GRPO/GKD/SDFT）
- Trainer API 支持自定义训练循环，训练循环本地运行、权重更新在云端 GPU
- 导出 LoRA 适配器或 merged_hf/gguf/ollama 格式，支持 --push-to 发布到 Hugging Face
- 本地队列与仪表盘：grad-server + 私有 Valkey，自动下载 PostgreSQL 17，无需 Docker/Node.js

## 适用场景

- 把生产 trace 训练成模型路由或安全分类器
- 从 Hugging Face 数据集训练任务专用小模型并下载 LoRA 到自有 GPU 服务
- 用 Trainer API/SDK 在 CI 中自动化训练流程
- 在本地（CPU/MPS/CUDA/ROCm）跑完整训练与导出流程

## 场景标签

`微调` `强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L23: `grad` is an open-source post-training stack for building task-specific models.
> L27: `grad` makes training and deploying these models easy. It does that by providing a CLI to manage training jobs, and
> L29: You can run it locally (`grad local`), self-host on Kubernetes, or use Gradiated. You keep your data and own your m

## 星数曲线

```mermaid
xychart-beta
    title "Gradiated/grad 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 1683
    line [8, 9, 829, 1128, 1394, 1480, 1509, 1531]
```

2026-12-10 8 → 2026-12-21 1,531（+1,523）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `f51108a3bb06` · [字段定义](../../DATASET.md)*
