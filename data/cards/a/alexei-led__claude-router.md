# alexei-led/claude-router

⭐ 101 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/alexei-led/claude-router) · 个人维护

**为 Claude Code 每轮对话自动选模型与力度的插件**

以 Claude Code 插件形式安装，内置小分类器对每轮提示评定难度层级（micro/low/medium/high）与活动类型，再按可编辑的路由表决定使用的模型与 effort，并将决策显示在提示上方的信息带中；仅在证据充分、上下文匹配且缓存成本可接受时切换。分类器可选 Jev（默认）、Clef、OpenAI、Valar 或本机 Ollama；提供 /router 系列命令控制开关、成本/质量倾向、层级锁定与会话报告。成本展示为标价估算而非实测节省。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每轮提示自动评定 tier 与 activity，按可编辑路由表选择模型与 effort
- 分类器可选 Jev/Clef/OpenAI/Valar 或本机 Ollama（默认不出本机）
- 发送前对疑似密钥文本做掩码处理
- /router 命令支持开关、cost/quality 模式、pin 层级与决策追溯

## 适用场景

- 让简单提示自动使用轻量模型以降低标价成本
- 在不手动换模型的情况下按任务类型调整模型强度
- 查看会话内每轮路由决策与成本估算

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: **A Claude Code plugin that picks a fitting model and effort for each turn, and shows its choice above your prompt.*
> L23: 1. A small classifier rates the turn: a **tier** (how hard) and an **activity** (what kind of work).
> L25: 3. Claude Code sends the request itself. Router selects the model and effort. It is not a proxy.

## 星数曲线

```mermaid
xychart-beta
    title "alexei-led/claude-router 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 50 --> 105
    line [54, 55, 56, 55, 81, 95, 96, 97, 98, 97, 100, 101, 101]
```

2026-12-04 54 → 2027-01-02 101（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `220c1524f8b8` · [字段定义](../../DATASET.md)*
