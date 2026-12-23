# Gen-Verse/PAST-Bench

⭐ 42 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Gen-Verse/PAST-Bench) · [官网](https://arxiv.org/abs/2608.04003) · 组织维护

**评测持久型个人 Agent 跨会话自我改进能力的基准**

PAST-Bench 是一个面向持久型 Agent 的评测基准：以有序任务族序列（26 个任务族、204 个 episode）衡量跨会话经验留存是否改进后续表现，覆盖 Memory、Procedural Reuse、Information Gathering、Update 四类能力，并配合 persistence-on/off 对照与 trace 级证据做机制归因。附带的 Hermes+ 框架在 agent 循环中加入 Plan/Render/Route/Gate/Close 五个机制以改进经验咨询、表示、路由、检索与更新。运行需 Python 3.11+、uv、Docker 守护进程与各模型 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 个任务族、204 个 episode 的跨会话改进评测，含 persistence-on/off 对照
- 输出 sequence_results/summary/comparison 三类 JSON 结果与 delta 分数
- 附带 Hermes+ 诊断驱动框架（五机制）及消融实验脚本
- 提供 MiniMax/GLM/Kimi/DeepSeek/GPT 多模型 profile 配置

## 适用场景

- 评测自研 Agent 是否从历史经验中持续改进
- 对比不同模型或不同 agent 框架的跨会话表现
- 对经验记忆机制做消融分析

## 场景标签

`Agent 记忆` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L18: **PAST-Bench** is a benchmark for evaluating and attributing cross-session improvement in persistent agents. Rather
> L22: - **PAST-Bench: a controlled benchmark for attributable cross-session improvement.** PAST-Bench evaluates agents th
> L218: ├── src/past_bench/           # benchmark runner, graders, metrics, and adapters

## 星数曲线

```mermaid
xychart-beta
    title "Gen-Verse/PAST-Bench 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-10", "2026-12-20", "2026-12-23"]
    y-axis "stars" 37 --> 43
    line [38, 39, 40, 41, 42, 42]
```

2026-11-24 38 → 2026-12-23 42（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `69dc66449ea6` · [字段定义](../../DATASET.md)*
