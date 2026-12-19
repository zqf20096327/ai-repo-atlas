# pancsta/secai

⭐ 93 · Go · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/pancsta/secai) · [官网](https://ai-gents.work) · 个人维护

**面向开发者的本地优先 AI 工作流框架**

Golang 编写的本地优先 AI 工作流框架，基于 asyncmachine-go 状态机以图方式建模 agent 行为，支持中断、并发与容错。每个 bot 由多个 prompt 状态构成，经关系与协商达成状态共识，自带调试器、REPL、DB 浏览器、日志查看器与 OpenTelemetry/Prometheus 可观测性工具，以单文件形式发布。通过 git clone 示例仓库起步，用 task 管理构建；自 v0.3.0 起采用 GPL 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于状态机的多 prompt agent 建模，图式执行流支持中断、并发与容错
- 内嵌调试器、REPL、D2 图表、DB 浏览器、日志查看器等开发工具
- 提供 TUI 与 Web UI，aRPC 支持跨多服务器与浏览器的网络透明访问
- 状态激活/转移矩阵可训练本地 ML 模型（PacMan 示例）

## 适用场景

- 构建长生命周期、具备结构化记忆的 AI agent
- 需要精细调试与可观测性的复杂 AI 工作流开发
- 以示例为模板快速搭建自定义 bot

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **secai** is a Golang framework for _Local-first AI Workflows_, implemented using a special state machine which exce
> L267: groups, which happens through stateful dialog, state piping, and aRPC. The underlying workflow engine asyncmachine

## 星数曲线

```mermaid
xychart-beta
    title "pancsta/secai 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-19"]
    y-axis "stars" 91 --> 94
    line [92, 93, 93]
```

2026-11-20 92 → 2026-12-19 93（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ac785eb13459` · [字段定义](../../DATASET.md)*
