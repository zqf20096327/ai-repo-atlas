# alexei-led/claude-router

⭐ 98 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/alexei-led/claude-router) · 个人维护

**Claude Code 插件：按每轮任务自动选模型与努力档位**

作为 Claude Code 插件运行：由小型分类器对每轮提示打分（micro/low/medium/high 四档与活动类型），Router 仅在证据充分、上下文合适、缓存成本可接受时切换模型与努力档位，并在提示上方的桌面条带显示选择与原因。路由表可完全自定义，支持 Jev（默认）、Clef、OpenAI、Valar 或本地 Ollama 分类器，且本身不是代理——请求仍由 Claude Code 发出。提供 /router 面板、用法统计与成本估算，仅所选分类器接收提示文本，发送前做密钥掩码。安装依赖较新的 Claude Code 版本。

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

- 小型分类器按难度与活动类型评定每轮 tier
- 仅在证据/上下文/缓存成本达标时切换模型，非代理
- 可配置路由表与 cost/balanced/quality 模式
- 支持 Jev/Clef/OpenAI/Valar/Ollama 多种分类器，Ollama 默认不出本机

## 适用场景

- 让 commit message 等简单任务自动用低档模型、复杂调试用高档模型
- 在 Claude Code 中跟踪每轮路由决策与估算成本
- 用本地 Ollama 分类器避免提示文本离开本机

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: **A Claude Code plugin that picks a fitting model and effort for each turn, and shows its choice above your prompt.*
> L23: 1. A small classifier rates the turn: a **tier** (how hard) and an **activity** (what kind of work).
> L25: 3. Claude Code sends the request itself. Router changes only the model and effort. It is not a proxy.

## 星数曲线

```mermaid
xychart-beta
    title "alexei-led/claude-router 星数(近 15 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 43 --> 103
    line [48, 49, 50, 52, 53, 54, 55, 56, 55, 81, 95, 96, 97, 98, 98]
```

2026-11-22 48 → 2026-12-21 98（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `96893c57bb88` · [字段定义](../../DATASET.md)*
