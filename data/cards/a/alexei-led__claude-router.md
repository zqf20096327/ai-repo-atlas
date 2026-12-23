# alexei-led/claude-router

⭐ 98 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/alexei-led/claude-router) · 个人维护

**为 Claude Code 每轮对话自动选模型与努力等级的路由插件**

以 Claude Code 插件形式安装，内置小型分类器对每轮 prompt 评定难度档（micro/low/medium/high）与活动类型，再按可编辑的路由表切换模型与 effort；仅当证据充分、上下文匹配且缓存成本可接受时才切换，自称非代理。支持 Jev（默认）、Clef、OpenAI、Valar 或本地 Ollama 分类器，发送前对疑似密钥文本做遮蔽。提供桌面横幅显示当前路由、成本估算与 /router 系列命令控制，成本为按标价的估算值，README 明确不构成节省证明。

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

- 每轮自动评定 tier 与 activity，按可编辑路由表切换模型与 effort
- 分类器可选 Jev/Clef/OpenAI/Valar/本地 Ollama，Ollama 默认不出本机
- /router 命令行与 desktop band：开关、pin、effort 调整、成本报告与决策追溯
- 发送前遮蔽疑似密钥文本

## 适用场景

- 让 Claude Code 里简单提交信息走低配模型、复杂调试走高配模型
- 按 cost 或 quality 模式控制路由倾向
- 本地 Ollama 分类器避免 prompt 文本外发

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
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 45 --> 102
    line [49, 50, 52, 53, 54, 55, 56, 55, 81, 95, 96, 97, 98, 98]
```

2026-11-24 49 → 2026-12-23 98（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e0818c4e3fa7` · [字段定义](../../DATASET.md)*
