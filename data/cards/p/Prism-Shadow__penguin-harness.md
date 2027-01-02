# Prism-Shadow/penguin-harness

⭐ 4,240 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Prism-Shadow/penguin-harness) · [官网](https://penguin.ooo/) · 组织维护 · 中文 README

**多模型自进化 agent 运行底座：托管、评测并迭代你的 agent 应用**

以桌面应用、Web App、CLI 和 SDK 形式提供的 Harness OS：在一个底座上统一管理多个 agent 应用，共享模型 token 调度与 Agent Memory。内置 20+ 自进化算法（OPRO、APE、ACE 等）在模型固定的情况下迭代 agent 的提示词、Skills、工具与 hooks，并在 Benchmark 分数提升时保留版本。功能覆盖浏览器自动化、计算机操作、App Center、插件市场、定时任务、沙箱与成本统计；README 声称以 Claude Code 的一小部分成本运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20+ RSI 自进化算法，Optimizer 与并行 Evaluators 按 Benchmark 分数保留版本
- 一句话生成 agent 应用并热重载，版本可回滚
- 内置 provider 目录与自定义 OpenAI 协议端点，覆盖 1000+ 模型
- Agent API（AMSP 流）、SDK 与 CLI 嵌入引擎

## 适用场景

- 在统一底座上托管和管理多个 agent 应用
- 用基准评测自动迭代 agent 提示词与 Skills
- 通过 CLI 单命令跑数据分析类任务
- 把 agent 接入飞书/Telegram/QQ/微信机器人

## 场景标签

`Agent 记忆` `提示工程` `浏览器自动化` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L35: PenguinHarness is a Harness OS: your agent apps run on one base that shares model tokens and Agent Memory, and they
> L53: |RSI algorithms|20+ self-evolution algorithms, such as OPRO, APE and ACE, improve an agent's prompts, Skills, tools
> L63: |Models|1000+ models from the built-in provider catalog and custom OpenAI-protocol endpoints, chosen per conversati

## 星数曲线

```mermaid
xychart-beta
    title "Prism-Shadow/penguin-harness 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3306 --> 4320
    line [3390, 3396, 3399, 3405, 3418, 3426, 3494, 3799, 3830, 3881, 3904, 3914, 3949, 3983, 4008, 4031, 4094, 4142, 4149, 4165, 4187, 4199, 4206, 4223, 4231, 4236, 4236]
```

2026-12-04 3,390 → 2027-01-02 4,236（+846）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e21466ed8af7` · [字段定义](../../DATASET.md)*
