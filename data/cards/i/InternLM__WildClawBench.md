# InternLM/WildClawBench

⭐ 540 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/InternLM/WildClawBench) · [官网](https://internlm.github.io/WildClawBench/) · 组织维护 · 中文 README

**在真实 OpenClaw 环境中评测 AI agent 的 60 任务基准**

WildClawBench 将 agent 置于运行中的 OpenClaw 实例内，执行 60 个原创任务，覆盖生产力流程、代码、社交交互、检索、创意合成与安全对齐 6 类，任务跨越英文与中文。每个任务在独立 Docker 容器中运行，评测代码在本仓库，任务数据以三个 Hugging Face 数据集分发（含 Harbor 格式与带评分的轨迹集）。提供模型与 harness 两套排行榜，支持 OpenClaw、Claude Code、Codex CLI、Hermes Agent 四种脚手架。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60 个原创任务跨 6 类别，覆盖英文与中文
- OpenClaw、Claude Code、Codex CLI、Hermes Agent 四种 harness 执行同一任务套件
- 每任务独立 Docker 容器运行，评分脚本在执行后才注入
- 发布带评分的轨迹数据集（720 条，12 个模型）

## 适用场景

- 复现论文中的 agent 基准评测并给自有模型打分
- 对比同一模型在不同 agent 脚手架下的表现
- 挖掘带评分的长程 agent 轨迹用于分析

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L21: **WildClawBench** is an agent benchmark that tests what actually matters: can an AI agent do real work, end-to-end,
> L43: - **Four agent harnesses, one task suite.** OpenClaw, Claude Code, Codex CLI, and Hermes Agent all execute the same
> L44: - **Reproducible & isolated.** Each task runs in its own Docker container. Same image, same data, same grading code

## 星数曲线

```mermaid
xychart-beta
    title "InternLM/WildClawBench 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-16", "2026-12-20", "2026-12-26"]
    y-axis "stars" 534 --> 541
    line [535, 536, 537, 538, 539, 540, 540]
```

2026-11-27 535 → 2026-12-26 540（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `53bf483cab86` · [字段定义](../../DATASET.md)*
