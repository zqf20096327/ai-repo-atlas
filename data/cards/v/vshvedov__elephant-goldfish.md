# vshvedov/elephant-goldfish

⭐ 103 · Python · MIT · 推送 2026-11-04 · [GitHub](https://github.com/vshvedov/elephant-goldfish) · [官网](https://drensin.medium.com/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874) · 个人维护

**为 AI 编程 agent 提供第二视角审查的可复用工作流**

一套装在 Claude Code、Codex、Gemini CLI、Cursor、Grok Build 中的 agentic 工作流：主会话保留上下文，另起不带历史的新 agent 对问题、设计或 diff 做独立审查，用于暴露首次决策中被忽略的假设。提供 6 个命令覆盖问答、头脑风暴、PRD、新功能、修 bug 与提交前审查；通过 GitHub CLI 拉取各 agent 的适配器 BOOTSTRAP.md 安装，安装时对比变更以保留项目自定义。审查会显式报告缺口，不会静默提交代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个工作流命令：问答、头脑风暴、PRD、新功能、修 bug、提交前审查
- 新开无上下文 agent 做独立审查，避免主会话惯性假设
- 支持 5 个 agent 宿主的适配器，且可共存
- 安装与更新对比变更，保留项目级自定义

## 适用场景

- 在实现新功能前让独立 agent 审查设计方案
- 修 bug 时获取独立诊断并留存失败记录
- 把跨会话的需求拆成编号任务逐个执行
- 提交前分别审查暂存、未暂存与未跟踪的改动

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: A small workflow harness for Claude Code, Codex, Gemini CLI, Cursor and Grok Build.
> L13: ## Pick a workflow
> L28: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "vshvedov/elephant-goldfish 星数(近 18 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-28"]
    y-axis "stars" 47 --> 108
    line [54, 71, 75, 86, 88, 89, 90, 52, 94, 97, 98, 99, 98, 100, 101, 102, 103, 103]
```

2026-10-26 54 → 2026-11-28 103（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `fcf668d16f9b` · [字段定义](../../DATASET.md)*
