# Gradiated/grad

⭐ 1,658 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Gradiated/grad) · [官网](https://gradiated.com/docs/training) · 组织维护

**开发者后训练栈：用生产数据训练小型任务专用模型**

`grad` 提供一个开源后训练（post-training）栈，围绕 CLI 与四种语言 SDK（Python/TypeScript/Go/Rust）管理训练任务：从 Hugging Face、jsonl/parquet 或 Langfuse、Braintrust、PostHog 等追踪源导入数据，通过预置 recipe（Router、DecisionModel、SFT、Embedding 等）生成配置与成本估算，再提交训练并部署或下载 LoRA 权重。可本地运行、自托管于 Kubernetes 或使用托管服务；Trainer API 支持自定义训练循环与 GRPO 等强化学习方法。项目处于 Beta 阶段，API 可能变动。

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

- CLI + Python/TypeScript/Go/Rust 四种 SDK 管理训练任务
- 预置 recipe：路由器、决策模型、SFT LoRA、嵌入微调、RL（GRPO/DAPO/GKD 等）
- --plan 标志给出训练配置与预估成本
- 支持本地运行（grad local）、Kubernetes 自托管与托管服务三种形态

## 适用场景

- 把生产 traces 蒸馏成小型专用模型用于生产环境
- 训练模型路由器按质量门槛选最便宜模型
- 自有 GPU 上用 vLLM/SGLang 服务下载的 LoRA 权重
- 在 CI 或后台任务中用 SDK 自动化训练流程

## 场景标签

`微调` `MLOps` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L24: `grad` is an open-source post-training stack for building task-specific models.
> L28: `grad` makes training and deploying these models easy. It does that by providing a CLI to manage training jobs, and
> L30: You can run it locally (`grad local`), self-host on Kubernetes, or use Gradiated. You keep your data and own your m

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `c503a3b1297b` · [字段定义](../../DATASET.md)*
