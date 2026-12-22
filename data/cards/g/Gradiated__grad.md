# Gradiated/grad

⭐ 1,571 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Gradiated/grad) · [官网](https://gradiated.com/docs/training) · 组织维护

**面向开发者的开源后训练工具链：训练、评估并部署任务专用小模型**

grad 是一个开源后训练（post-training）工具链：通过 CLI 管理训练任务，将生产 trace 数据（Langfuse/LangSmith/Braintrust/PostHog）与 JSONL/Parquet/Hugging Face 数据集转换为 LoRA 微调模型（100M-27B），提供 SFT、Router、Decision 等预设 recipe 及 GRPO/DAPO 等 Trainer API 训练方法。可在本地（CPU/MPS/CUDA/ROCm）、Kubernetes 自托管或 Gradiated 云端运行；提供 Python/TypeScript/Go/Rust SDK，导出格式含 merged_hf、peft_dir、gguf、ollama，支持自建推理服务。当前为 Beta，API 可能变动。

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

- 本地/Self-host/云三种运行方式，Rust CLI 无需 Docker、Node.js 或服务端即可直接运行
- SFT/Router/DecisionModel 等预设 recipe，Trainer API 支持 GRPO/DAPO/Dr. GRPO/GKD/SDFT
- 训练产物导出为 merged_hf/peft_dir/gguf/ollama 多种格式，可经 vLLM/SGLang 自行服务
- Python/TypeScript/Go/Rust 四种 SDK，支持在 CI 中自动化训练

## 适用场景

- 把生产环境的调用 trace 转成低成本的任务专用小模型
- 训练模型路由器，在质量达标前提下选择更便宜模型
- 在本地 GPU 上做 LoRA/QLoRA 微调并导出适配器权重
- 用 SDK 在 CI 流水线中编排训练与评估任务

## 场景标签

`微调` `强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L24: `grad` is an open-source post-training stack for building task-specific models.
> L28: `grad` makes training and deploying these models easy. It does that by providing a CLI to manage training jobs, and
> L30: You can run it locally (`grad local`), self-host on Kubernetes, or use Gradiated. You keep your data and own your m

## 星数曲线

```mermaid
xychart-beta
    title "Gradiated/grad 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 1727
    line [8, 9, 829, 1128, 1394, 1480, 1509, 1531, 1571]
```

2026-12-10 8 → 2026-12-22 1,571（+1,563）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `d4ac80a5ca90` · [字段定义](../../DATASET.md)*
