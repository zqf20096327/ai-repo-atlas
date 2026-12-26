# TobiasLogic/stratavell

⭐ 85 · Go · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/TobiasLogic/stratavell) · 个人维护

**为长时运行 LLM agent 提供上下文管理与无损检索的引擎**

用 Go 编写的 provider-agnostic 上下文管理引擎：将每条消息、工具调用与输出写入不可变本地日志，每次模型请求由该日志组装成视图——近期内容逐字保留、旧内容以摘要与掩码呈现、用户长期指令置顶、其余内容按 id 可精确检索；摘要异步生成且请求布局面向 prompt cache 命中。以 Go 库、HTTP API、Unix socket、MCP server 及单一静态可执行文件形式在本地运行，无外部数据库、无嵌入模型、无 API key。声明为 research preview（v0.2.1），真实自主编码任务性能尚未评估。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 不可变本地日志支撑的无损检索（memory_search/memory_expand 等）
- 异步摘要与 cache-aware 请求布局
- 三种完整集成模式（Go SDK/HTTP/Unix socket）加 MCP 被动模式
- 纯本地运行，无需外部数据库、嵌入模型或 API key

## 适用场景

- 为长会话编码 agent 压缩上下文并保留可恢复的事实细节
- 通过 MCP 为不可修改的宿主提供记忆归档与检索
- 在自建 agent loop 中控制 token 预算与 prompt cache 命中

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: Stratavell is a provider-agnostic context management engine for long-running LLM agents, written in Go. It keeps eve
> L17: It runs fully locally as a Go library, an HTTP API over TCP or a Unix socket, an MCP server and a single static exe
> L163: The first three are **full inference-loop integration**. The host routes every model request through `assemble`, a

## 星数曲线

```mermaid
xychart-beta
    title "TobiasLogic/stratavell 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-26"]
    y-axis "stars" 84 --> 90
    line [89, 88, 87, 86, 85, 85]
```

2026-12-05 89 → 2026-12-26 85（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f399ec98cce2` · [字段定义](../../DATASET.md)*
