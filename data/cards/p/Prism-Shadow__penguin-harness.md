# Prism-Shadow/penguin-harness

⭐ 3,354 · TypeScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/Prism-Shadow/penguin-harness) · [官网](https://penguin.ooo/) · 组织维护 · 中文 README

**面向开发者的 agent 自进化（RSI）框架，自动优化 harness**

开源的 agent 递归自改进（RSI）框架：模型固定，由 agent 迭代优化另一 agent 的 harness——prompts、Skills、工具与 hooks。内置 10 种 RSI 算法插件（OPRO、APE、ACE、AWM 等）与 17 个 Docker 运行的 Benchmark，所有候选版本有快照且得分进入工作台。以桌面应用、Web App、CLI 和 SDK 四种形态分发，支持自定义 OpenAI 协议端点接入在线与本地模型。维护者为 PrismShadow 团队（含 LlamaFactory 作者）。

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

- 10 种 RSI 算法插件运行在同一套 Benchmark 与快照机制上
- 17 个内置 Benchmark 以 Harbor 任务在 Docker 中运行
- 一句话生成 agent 应用（含页面与运行说明）
- 桌面应用 / Web App / CLI / SDK 四种形态，支持自定义 OpenAI 协议端点

## 适用场景

- 为固定模型自动迭代优化 agent 的 prompts 与 Skills
- 在统一 Benchmark 上评估和快照 agent 的每一轮改动
- 用一句话让 agent 生成一个小型应用

## 场景标签

`模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L37: PenguinHarness is an open-source framework for agent self-evolution (recursive self-improvement, RSI). The model st
> L39: - **Every RSI algorithm in one framework.** Default, OPRO, APE, ACE, AWM, SkillAdam, SkillOpt, OpenSkill and TRACE 
> L117: ## Supported models

## 星数曲线

```mermaid
xychart-beta
    title "Prism-Shadow/penguin-harness 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 2900 --> 3395
    line [2992, 3024, 3059, 3071, 3078, 3090, 2941, 3196, 3207, 3215, 3222, 3230, 3237, 3244, 3252, 3262, 3272, 3289, 3294, 3297, 3301, 3310, 3326, 3337, 3345, 3350, 3354]
```

2026-10-28 2,992 → 2026-11-30 3,354（+362）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `84b673e27d16` · [字段定义](../../DATASET.md)*
