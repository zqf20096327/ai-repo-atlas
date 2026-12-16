# Gradiated/grad

⭐ 829 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Gradiated/grad) · [官网](https://gradiated.com/docs/training) · 组织维护

**给开发者的开源后训练栈：训练、评估并部署任务专用小模型**

grad 将生产环境的 trace 数据转化为小型任务专用模型（100M-27B 参数）：提供 CLI 管理训练任务，预置 Router/Decision/SFT/DPO/GRPO 等 8 种 recipe，覆盖 LoRA 微调、蒸馏、嵌入调优与 RL（GRPO/DAPO/GKD 等），并有 Trainer API 支持自定义训练循环。数据可从 Hugging Face、Langfuse、Braintrust、PostHog 等导入。本地可用 grad local up 运行，亦可自托管于 Kubernetes（依赖 Postgres/S3/Redis），或使用其云服务。提供 Python/TypeScript/Go/Rust 四种 SDK，CLI 支持 --json 输出，README 称其设计面向 agent 友好。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 种预置 recipe：路由、决策模型、SFT、DPO、GRPO、蒸馏、嵌入等
- Trainer API 实现训练循环与云端 GPU 权重更新分离
- 四种语言 SDK（Python/TypeScript/Go/Rust）与 agent 友好的 CLI
- 本地栈内置 CPU 测试模型，可无 GPU 跑通全流程

## 适用场景

- 把生产 trace 数据微调成小模型用于模型路由或安全分类
- 在 CI 中用 SDK 自动化训练与回归评估
- 自托管训练栈，数据与模型权重保留在自己基础设施内
- 下载 LoRA 权重用自己的 GPU 通过 vLLM/SGLang 部署

## 场景标签

`微调` `强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L25: `grad` is an open-source post-training stack for building task-specific models.
> L29: `grad` makes training and deploying these models easy. It does that by providing a CLI to manage training jobs, and
> L31: You can run it locally (`grad local up`), self-host on Kubernetes, or use Gradiated. You keep your data and own you

## 星数曲线

```mermaid
xychart-beta
    title "Gradiated/grad 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16"]
    y-axis "stars" 0 --> 911
    line [8, 9, 829]
```

2026-12-10 8 → 2026-12-16 829（+821）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `3c073cbbea44` · [字段定义](../../DATASET.md)*
