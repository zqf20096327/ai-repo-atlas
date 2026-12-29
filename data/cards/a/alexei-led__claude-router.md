# alexei-led/claude-router

⭐ 100 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/alexei-led/claude-router) · 个人维护

**为 Claude Code 每轮对话自动选模型与推理力度的插件**

以 Claude Code 插件形式运行：内置分类器对每轮 prompt 评定档位（micro/low/medium/high）与活动类型，Router 按可自定义的路由表切换模型与 effort，仅在证据充分、上下文与缓存成本可接受时切换；README 声明它不是代理，请求仍由 Claude Code 发出。分类器可选 Jev（默认）、Clef（经 Cloudflare）、OpenAI、Valar，或本地 Ollama（默认文本不出本机）。通过 Claude Code 插件市场安装，提供 /router 系列命令与用量/成本估算视图。成本为标价估算，文档声明不构成节省证明。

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

- 小分类器为每轮对话评级并据此切换模型与 effort
- 路由表可自定义，支持 cost/balanced/quality 模式与按档固定
- 分类器支持 Jev/Clef/OpenAI/Valar 与本地 Ollama（文本默认不出本机）
- /router decisions 查看每轮路由决策原因，Usage 页对比无路由的估算成本

## 适用场景

- 让提交信息等简单 prompt 自动落到低档模型
- 复杂任务自动升档到更高 effort 的模型
- 用本地 Ollama 分类以避免 prompt 文本外发

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: **A Claude Code plugin that picks a fitting model and effort for each turn, and shows its choice above your prompt.*
> L23: 1. A small classifier rates the turn: a **tier** (how hard) and an **activity** (what kind of work).
> L25: 3. Claude Code sends the request itself. Router selects the model and effort. It is not a proxy.

## 星数曲线

```mermaid
xychart-beta
    title "alexei-led/claude-router 星数(近 14 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-28", "2026-12-29"]
    y-axis "stars" 48 --> 104
    line [52, 53, 54, 55, 56, 55, 81, 95, 96, 97, 98, 97, 100, 100]
```

2026-11-30 52 → 2026-12-29 100（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `4273c8a4fd00` · [字段定义](../../DATASET.md)*
