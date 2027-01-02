# InternLM/WildClawBench

⭐ 541 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/InternLM/WildClawBench) · [官网](https://internlm.github.io/WildClawBench/) · 组织维护 · 中文 README

**在真实 OpenClaw 环境中端到端评测 AI agent 的基准**

WildClawBench 将被测 agent 置于运行中的 OpenClaw 实例里执行 60 个原创任务，覆盖生产力流程、代码智能、社交交互、检索、创意合成与安全对齐 6 类，含中英文任务。评测代码在本仓库，基准数据以三个 Hugging Face 数据集分发（原始格式、Harbor 格式、已评分轨迹）。每个任务在独立 Docker 容器中运行，评分脚本仅在 agent 结束后注入。提供模型与 harness 两类排行榜，支持 OpenClaw、Claude Code、Codex CLI、Hermes Agent 四种 harness。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60 个原创任务分 6 类，运行在真实 OpenClaw 环境而非模拟器
- 四套 harness 执行同一任务套件，区分模型能力与 scaffolding
- 每任务独立 Docker 容器，评分脚本事后注入以保证可复现
- 轨迹数据集含 720 条已评分轨迹，可下载用于分析或训练

## 适用场景

- 在统一任务集上评测自家模型或 agent 的端到端能力
- 用 Harbor 格式数据集接入已有评测流程
- 下载已评分轨迹分析 agent 长时程行为

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L21: **WildClawBench** is an agent benchmark that tests what actually matters: can an AI agent do real work, end-to-end,
> L48: The evaluation code lives in this repository; the benchmark data ships as three Hugging Face datasets — pick the on
> L53: |**WildClawBench-Harbor**|All 60 tasks repackaged in the Harbor format|Evaluate any Harbor-supported agent with a s

## 星数曲线

```mermaid
xychart-beta
    title "InternLM/WildClawBench 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-16", "2026-12-20", "2026-12-31", "2027-01-02"]
    y-axis "stars" 535 --> 542
    line [536, 537, 538, 539, 540, 541, 541]
```

2026-12-03 536 → 2027-01-02 541（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7e596f44d457` · [字段定义](../../DATASET.md)*
