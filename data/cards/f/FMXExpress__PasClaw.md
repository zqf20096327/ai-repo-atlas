# FMXExpress/PasClaw

⭐ 73 · Pascal · MIT · 推送 2026-12-19 · [GitHub](https://github.com/FMXExpress/PasClaw) · [官网](https://pasclaw.dev/) · 个人维护

**Object Pascal 编写的个人 AI agent 框架，含 CLI 与 HTTP 网关**

以 Delphi/FPC Object Pascal 实现的个人 AI agent：提供命令行助手、HTTP 网关、OpenAI 兼容 API、内嵌 Web UI、定时任务、技能与渠道集成。内置约 26 项 provider 目录（三种协议族，SSE 流式）、fallback 链与可选自动路由、约 30 个内置工具（文件沙箱、shell、web 搜索、SQLite FTS+本地向量记忆、MCP 桥接）、子 agent 派发，并可同时作为 MCP server。单文件原生二进制约 4–5 MB，运行依赖 SQLite 库与 OpenSSL；亦可在 Docker 中运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 26 项 provider 目录覆盖 Anthropic/OpenAI/Gemini 三种协议族，支持 SSE 流式与 fallback 链
- 内置工具集含沙箱文件操作、shell、6 家 web 搜索、SQLite FTS5+本地 MiniLM 混合记忆检索
- MCP 双传输客户端与 MCP server 能力，支持渐进式工具披露
- DOS 与 Windows XP 构建可运行

## 适用场景

- 在终端或浏览器中与带工具调用的个人 AI 助手对话
- 通过 ACP 在 Zed/JetBrains IDE 中驱动 agent
- 以 MCP server 向 Claude Desktop/Cursor/Codex 暴露记忆与知识库检索工具

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: PasClaw is an ultra-lightweight personal AI agent written in Delphi Object Pascal. It is a Delphi/FPC port inspired 
> L54: **LLM providers** — ~26-entry catalog covering Anthropic Messages, OpenAI Chat Completions, Google Gemini `generate
> L91: **MCP** — both transports. Stdio MCP via spawned subprocess + JSON-RPC over pipes, and Streamable HTTP MCP (handles

## 星数曲线

```mermaid
xychart-beta
    title "FMXExpress/PasClaw 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-19"]
    y-axis "stars" 66 --> 74
    line [67, 68, 69, 70, 71, 72, 73, 73]
```

2026-11-20 67 → 2026-12-19 73（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `640a9d93df95` · [字段定义](../../DATASET.md)*
