# Gradiated/grad

⭐ 1,480 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Gradiated/grad) · [官网](https://gradiated.com/docs/training) · 组织维护

**开发者后训练工具链：从生产轨迹训练部署任务专用小模型**

面向开发者的开源后训练（post-training）栈，围绕 CLI 与 SDK 构建：从 Hugging Face、jsonl/parquet 文件或 Langfuse/LangSmith/Braintrust/PostHog 等轨迹源导入数据，套用 Router/SFT/DPO/GRPO 等预置 recipe 生成 100M-27B 参数的任务专用模型，支持训练成本预估、本地/云端/Kubernetes 部署、LoRA 权重下载与自托管。MIT 许可，自托管依赖 Postgres 与 S3，当前处于 beta，API 可能变动。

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

- CLI 管理训练任务并支持 --plan 成本/设备预估
- 预置 recipe：Router、DecisionModel、SFT 等，含 GRPO/DAPO/GKD 等训练方法
- 支持 --device cpu/mps/cuda/rocm 本地训练与 LoRA adapter 导出
- 提供 Python、TypeScript、Go、Rust 四种 SDK

## 适用场景

- 用生产环境调用轨迹训练模型路由器以降低推理成本
- 将长系统提示压缩为可部署的决策模型
- 下载 LoRA 权重在自己的 GPU 上用 vLLM/SGLang 自行推理
- 本地跑训练队列与 dashboard 管理数据集和评估

## 场景标签

`微调` `强化学习` `MLOps` · 领域:训练与推理

## 证据(README 行号)

> L23: `grad` is an open-source post-training stack for building task-specific models.
> L27: `grad` makes training and deploying these models easy. It does that by providing a CLI to manage training jobs, and
> L29: You can run it locally (`grad local`), self-host on Kubernetes, or use Gradiated. You keep your data and own your m

## 星数曲线

```mermaid
xychart-beta
    title "Gradiated/grad 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 1627
    line [8, 9, 829, 1128, 1394, 1480]
```

2026-12-10 8 → 2026-12-19 1,480（+1,472）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e1c89b2428a0` · [字段定义](../../DATASET.md)*
