# Gradiated/grad

⭐ 1,128 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Gradiated/grad) · [官网](https://gradiated.com/docs/training) · 组织维护

**开发者的后训练工具链：把生产数据训练成专用小模型**

grad 是一个开源后训练（post-training）工具链，围绕小参数量（100M-27B）任务专用模型的训练、评估与部署展开：提供 CLI 管理训练任务，内置 Router、DecisionModel、SFT、DPO、GRPO 等配方（recipes），可从 jsonl/parquet、Hugging Face 或 Langfuse/LangSmith/Braintrust/PostHog 等轨迹源导入数据。支持本地训练（CPU/MPS/CUDA/ROCm 设备选择）、Kubernetes 自托管或使用托管云；导出 LoRA 适配器、合并权重或 Ollama 格式。当前处于 beta，API 与配方可能变动。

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

- CLI 管理训练任务，8 种预定义配方（Router/SFT/DPO/GRPO 等）
- Trainer API 支持自定义训练循环，GRPO/DAPO/GKD 等方法已实现
- 本地运行可选 cpu/mps/cuda/rocm 设备，支持 --qlora 4-bit 训练与断点恢复
- 多语言 SDK（Python/TypeScript/Go/Rust）与自托管（Postgres+S3）

## 适用场景

- 把生产环境的 LLM 调用轨迹训练成路由或决策小模型
- 对自有数据做 LoRA 微调并在自己的 GPU 上用 vLLM 部署
- 在 CI 中用 SDK 自动化训练流水线
- 在本地队列与仪表盘中管理训练、评估和产物下载

## 场景标签

`微调` `强化学习` `MLOps` · 领域:训练与推理

## 证据(README 行号)

> L23: `grad` is an open-source post-training stack for building task-specific models.
> L27: `grad` makes training and deploying these models easy. It does that by providing a CLI to manage training jobs, and
> L29: You can run it locally (`grad local`), self-host on Kubernetes, or use Gradiated. You keep your data and own your m

## 星数曲线

```mermaid
xychart-beta
    title "Gradiated/grad 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 1240
    line [8, 9, 829, 1128]
```

2026-12-10 8 → 2026-12-17 1,128（+1,120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `0ffb62b60b1e` · [字段定义](../../DATASET.md)*
