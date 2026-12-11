# Prism-Shadow/penguin-harness

⭐ 3,426 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Prism-Shadow/penguin-harness) · [官网](https://penguin.ooo/) · 组织维护 · 中文 README

**自进化 Agent 应用基础平台：一条语句生成并持续调优 agent 应用**

PenguinHarness 是一个承载多个 agent 应用的统一基础平台：桌面应用、Web App、CLI 与 SDK 四种形态共享模型令牌调度与 Agent Memory。核心机制包括 Self-Evolution Workbench（Optimizer 与并行 Evaluators 在 Benchmark 上打分，仅在得分更高时保留新版本）、20+ 种自进化算法（OPRO、APE、ACE 等）在模型固定前提下调优提示词、Skills、工具与 hooks。限制：成本对比与基准排名均为项目自述数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20+ RSI 自进化算法，模型固定下调优提示词/Skills/工具/hooks
- Self-Evolution Workbench：得分更高才保留版本的自动迭代机制
- 一句话生成 agent 应用并热重载，支持版本回滚
- 内置浏览器自动化、Computer Use、Sandbox 与 MCP 支持

## 适用场景

- 用一句话描述需求，让 agent 自动生成并迭代应用
- 在统一平台上管理多个 agent 应用的令牌与记忆
- 对现有 agent 在 Benchmark 上做低成本自动调优
- 通过 Feishu/Telegram/QQ/WeChat 机器人远程控制 agent

## 场景标签

`Agent 框架` `Agent 记忆` `提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L37: PenguinHarness is a Harness OS: your agent apps run on one base that shares model tokens and Agent Memory, and they
> L41: - 🔁 **Self-evolving**: **20+ RSI algorithms** out of the box tune an agent from one sentence for under US$2, on a h
> L68: |SDK and CLI|Embed the engine with `@prismshadow/penguin-core`, or run tasks from the `penguin` command.|SDK, CLI|

## 星数曲线

```mermaid
xychart-beta
    title "Prism-Shadow/penguin-harness 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3202 --> 3446
    line [3222, 3230, 3237, 3244, 3252, 3262, 3272, 3289, 3294, 3297, 3301, 3310, 3326, 3337, 3345, 3350, 3354, 3362, 3373, 3390, 3396, 3399, 3405, 3418, 3426, 3426]
```

2026-11-12 3,222 → 2026-12-11 3,426（+204）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `40f7d75e0987` · [字段定义](../../DATASET.md)*
