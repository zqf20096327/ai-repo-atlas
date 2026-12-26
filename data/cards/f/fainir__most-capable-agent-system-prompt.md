# fainir/most-capable-agent-system-prompt

⭐ 902 · Shell · MIT · 推送 2026-12-25 · [GitHub](https://github.com/fainir/most-capable-agent-system-prompt) · [官网](https://dashob.com/agent-wall?utm_source=github&utm_medium=about&utm_campaign=system-prompt) · 个人维护

**一份让编码 agent 自建规划/验证/记忆系统的系统提示词**

单一可复制的系统提示词（约 2,950 行、23,000 tokens），粘贴为编码 agent（如 Claude Code、Codex、Cursor）的首条消息或系统提示词后，指示其检查工作区、生成能力矩阵与实现契约，并按 BUILD ORDER 逐步搭建任务图、文件记忆（AGENTS.md/plan.md/tasks.md 等）、eval harness 与自我改进循环。支持 harness-wrapper 与 native runtime 两种模式，可裁剪，可指向已有代码库。MIT 许可，无代码安装，仅为纯文本提示词。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一段提示词引导 agent 自建任务规划、验证与文件式记忆系统
- 支持 harness-wrapper 与 native runtime 两种实现模式
- 兼容任何可读写文件并运行 shell 命令的 agent，无工具专用语法
- 提供核心章节清单，支持裁剪与用户自定义约束块

## 适用场景

- 为长时运行任务搭建带计划与自检的 agent 工作系统
- 让 agent 会话之间通过项目文件延续记忆
- 在已有代码库上以可审查的分支方式扩展 agent 系统

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **One prompt that turns Claude Code, Codex or Cursor into an agent that plans, checks its own work, remembers and ke
> L18: 2. Start your agent in an empty folder (or in the repo you want it to extend) and paste the prompt as your first me
> L53: - **Harness-wrapper mode** keeps your current agent (Claude Code, Codex, and so on) as the execution engine and bui

## 星数曲线

```mermaid
xychart-beta
    title "fainir/most-capable-agent-system-prompt 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-23", "2026-12-26"]
    y-axis "stars" 889 --> 903
    line [890, 891, 893, 895, 896, 898, 900, 901, 902, 902]
```

2026-11-27 890 → 2026-12-26 902（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f8450bf2711a` · [字段定义](../../DATASET.md)*
