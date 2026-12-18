# Gradiated/grad

⭐ 1,394 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Gradiated/grad) · [官网](https://gradiated.com/docs/training) · 组织维护

**给开发者的开源后训练工具链：训练、评测并部署任务专用小模型**

grad 是一个开源后训练栈，提供 CLI 管理训练任务，并通过 recipe（路由、决策模型、SFT LoRA 微调、GRPO 等）把生产 trace 数据转成 100M-27B 参数的任务专用模型。可在本地运行（grad local）、Kubernetes 自托管或使用托管云；下载 LoRA 权重后可用 vLLM/SGLang 自行部署，或导出为 gguf/ollama 格式。提供 Python/TypeScript/Go/Rust 四种 SDK，支持断点续训与训练成本预估。当前处于 beta，API 与 CLI 参数可能变动。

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

- CLI + 多语言 SDK（Python/TypeScript/Go/Rust）管理训练、部署与导出
- Recipe 覆盖路由、决策模型、SFT/DPO/GRPO 等后训练场景
- 支持本地训练（cpu/mps/cuda/rocm 设备）、Kubernetes 自托管与云托管三种形态
- 导出 peft/gguf/ollama/merged_hf 等格式，支持 vLLM/SGLang 部署

## 适用场景

- 把生产 LLM trace 数据训成小型路由或安全分类模型
- 在自有 GPU 上微调 LoRA 适配器并部署
- 无需自建训练基础设施，通过 Trainer API 跑自定义训练循环

## 场景标签

`微调` `模型评测` `强化学习` `MLOps` · 领域:评测与运维

## 证据(README 行号)

> L23: `grad` is an open-source post-training stack for building task-specific models.
> L27: `grad` makes training and deploying these models easy. It does that by providing a CLI to manage training jobs, and
> L29: You can run it locally (`grad local`), self-host on Kubernetes, or use Gradiated. You keep your data and own your m

## 星数曲线

```mermaid
xychart-beta
    title "Gradiated/grad 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 1532
    line [8, 9, 829, 1128, 1394]
```

2026-12-10 8 → 2026-12-18 1,394（+1,386）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `d39d25b87a4f` · [字段定义](../../DATASET.md)*
