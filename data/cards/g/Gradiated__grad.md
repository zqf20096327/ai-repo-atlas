# Gradiated/grad

⭐ 1,746 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Gradiated/grad) · [官网](https://gradiated.com/docs/training) · 组织维护

**面向开发者的开源后训练栈：训练、评估并部署任务专用小模型**

grad 是开源 post-training 栈，从生产 trace 数据训练 100M-27B 参数的任务专用小模型，用于模型路由、安全分类、决策模型、嵌入等场景。提供 CLI 管理训练任务，内置 SFT、路由、决策模型、嵌入等预置 recipe；支持 .jsonl/.parquet、Hugging Face 及 Langfuse/LangSmith/Braintrust/PostHog 等来源导入数据。可本地运行、Kubernetes 自托管（依赖 Postgres + S3）或使用托管服务；提供 Python/TypeScript/Go/Rust 四种 SDK，Trainer API 支持自定义训练循环与 GRPO 等方法。当前处于 Beta，API 可能变动。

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

- CLI + 8 种预置 recipe（Router/SFT/DPO/GRPO 等，部分开发中）
- 从 Langfuse/LangSmith/Braintrust/PostHog 等导入生产 trace 数据
- Python/TypeScript/Go/Rust 四语言 SDK，支持 CI 自动化训练
- LoRA 权重可下载后用 vLLM/SGLang 自行部署

## 适用场景

- 把生产日志数据微调成便宜的小模型用于生产环境
- 训练一个按成本选模型的请求路由器
- 用 GRPO 等 RL 方法做可验证奖励训练
- 本地或 K8s 自托管训练平台管理团队模型

## 场景标签

`微调` `强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L24: `grad` is an open-source post-training stack for building task-specific models.
> L28: `grad` makes training and deploying these models easy. It does that by providing a CLI to manage training jobs, and
> L30: You can run it locally (`grad ui`), self-host on Kubernetes, or use Gradiated. You keep your data and own your mode

## 星数曲线

```mermaid
xychart-beta
    title "Gradiated/grad 星数(近 17 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 1919
    line [8, 9, 829, 1128, 1394, 1480, 1509, 1531, 1571, 1607, 1658, 1680, 1684, 1696, 1719, 1742, 1746]
```

2026-12-10 8 → 2026-12-31 1,746（+1,738）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `92146b6711fe` · [字段定义](../../DATASET.md)*
