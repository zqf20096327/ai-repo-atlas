# Prism-Shadow/penguin-harness

⭐ 3,405 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Prism-Shadow/penguin-harness) · [官网](https://penguin.ooo/) · 组织维护 · 中文 README

**面向开发者的 Agent 自进化（RSI）框架，固定模型、进化 harness**

PenguinHarness 是开源的 agent 自进化框架（递归自我改进）：模型保持不变，由 agent 迭代优化 harness（提示词、Skills、工具、hooks）。内置 10 种 RSI 算法插件（OPRO、APE、ACE、AWM、SkillAdam、TRACE 等）与 17 个 Benchmark，在 Docker 中以 Harbor 任务评测，每轮候选做快照并记分。形态覆盖桌面应用、Web App、CLI 与 SDK，提供浏览器自动化、工作台、远程机器与统一 Agent API。模型配置走多供应商与自定义 OpenAI 协议端点。许可 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 种 RSI 算法以插件形式在同一框架内运行
- 17 个内置 Benchmark，以 Harbor 任务在 Docker 中评测
- 桌面应用 / Web App / CLI / SDK 四种形态，共享 ~/.penguin/data
- Agent API 以 HTTP 输入、AMSP 事件流返回，回复可携带 UI（A2UI）

## 适用场景

- 为固定模型迭代优化 agent 的提示词与 Skills
- 在统一框架内对比多种 RSI 算法在 Benchmark 上的得分
- 一句话生成带页面的 agent 应用
- 通过 CLI/SDK 让外部程序或 agent 驱动本框架

## 场景标签

`提示工程` `模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L37: PenguinHarness is an open-source framework for agent self-evolution (recursive self-improvement, RSI). The model st
> L39: - **Every RSI algorithm in one framework.** Default, OPRO, APE, ACE, AWM, SkillAdam, SkillOpt, OpenSkill and TRACE 
> L45: Pick an algorithm, pick a Benchmark, and an agent improves another agent round by round. Every candidate is a new v

## 星数曲线

```mermaid
xychart-beta
    title "Prism-Shadow/penguin-harness 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3176 --> 3425
    line [3196, 3207, 3215, 3222, 3230, 3237, 3244, 3252, 3262, 3272, 3289, 3294, 3297, 3301, 3310, 3326, 3337, 3345, 3350, 3354, 3362, 3373, 3390, 3396, 3399, 3405, 3405]
```

2026-11-08 3,196 → 2026-12-08 3,405（+209）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b352db12a0f1` · [字段定义](../../DATASET.md)*
