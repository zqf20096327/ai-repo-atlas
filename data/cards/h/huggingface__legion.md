# huggingface/legion

⭐ 132 · Python · 推送 2026-12-06 · [GitHub](https://github.com/huggingface/legion) · 组织维护

**多 agent 协作编排工具：在容器中运行 agent 团队执行任务**

Legion 用于运行协作 agent 团队：每个 agent 运行在独立容器中，通过消息板共享发现并使用共享服务；控制器负责启动 agent、维持会话、跟踪状态与健康度，并报告进度与模型用量。可在本地笔记本、Hugging Face Jobs 或 Slurm 上运行，模型接入 Hugging Face Inference Providers 或自备 OpenAI 兼容端点，工具以 Python 函数添加，角色运行 Pi、Codex、Claude Code 等 harness。需 Python 3.12+ 与 uv；README 自述处于早期阶段，API 可能以破坏性方式变更。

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

- 每个 agent 运行独立容器，通过消息板与共享服务协作
- 支持本地、Hugging Face Jobs、Slurm 三种执行环境
- 模型接入 HF Inference Providers 或自备 OpenAI 兼容端点
- 以 Python 函数定义工具，通过 spec 配置团队规模与角色

## 适用场景

- 让多个 agent 分工协作完成 Harbor 任务环境中的任务
- 在 Slurm 集群上批量调度 agent 试验并跟踪用量
- 通过共享消息板让分布式 agent 交换发现结果
- 配置自定义任务数据集与工具扩展 agent 能力

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Run collaborating teams of agents on Harbor tasks. Each agent works in its own
> L10: Run from a laptop, on Hugging Face Jobs, or through Slurm. Use Hugging Face
> L12: as Python functions. Each role runs Pi, Codex, Claude Code or Antigravity

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/legion 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 14 --> 142
    line [24, 79, 98, 103, 107, 112, 118, 124, 126, 129, 132, 132]
```

2026-11-26 24 → 2026-12-08 132（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `fa55f824ba26` · [字段定义](../../DATASET.md)*
