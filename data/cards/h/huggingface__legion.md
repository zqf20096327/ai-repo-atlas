# huggingface/legion

⭐ 132 · Python · 推送 2026-12-06 · [GitHub](https://github.com/huggingface/legion) · 组织维护

**多 agent 协作集群编排器：容器化跑 Harbor 任务团队**

Legion（原名 Flock）以 CLI 形式协调多个 agent 在各自容器中协作完成 Harbor 任务：agent 通过消息板共享发现，控制器跟踪状态、健康与模型用量，报告进度。可在本机、Hugging Face Jobs 或 Slurm 上运行，模型端点用 Hugging Face Inference Providers 或任意 OpenAI 兼容接口，每个角色可运行 Pi、Codex、Claude Code 或 Antigravity 等 harness。任务以 HF 数据集形式发布，工具以 Python 函数形式添加。项目处于早期阶段，CLI 与 API 可能无弃用期直接变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个 agent 运行于独立容器，经消息板共享发现
- 支持本机、HF Jobs、Slurm 三种执行方式
- 支持 HF Inference Providers 与 OpenAI 兼容端点
- 任务发布为 HF 数据集，工具以 Python 函数添加

## 适用场景

- 让多个 agent 协作解决 AgentEscapeBench 等基准任务
- 在 Slurm 集群上批量运行 agent 任务试验
- 按角色分工让 agent 团队共建代码仓库

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Run collaborating teams of agents on Harbor tasks. Each agent works in its own
> L24: Legion coordinates Harbor agent trials, task environments, inference, and shared resources; the controller tracks s
> L12: as Python functions. Each role runs Pi, Codex, Claude Code or Antigravity

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/legion 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 14 --> 142
    line [24, 79, 98, 103, 107, 112, 118, 124, 126, 129, 132]
```

2026-11-26 24 → 2026-12-07 132（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `85ac29c43392` · [字段定义](../../DATASET.md)*
