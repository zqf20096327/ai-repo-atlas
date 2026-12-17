# FMXExpress/PasClaw

⭐ 73 · Pascal · MIT · 推送 2026-12-15 · [GitHub](https://github.com/FMXExpress/PasClaw) · [官网](https://pasclaw.dev/) · 个人维护

**Object Pascal 编写的轻量个人 AI agent 框架，带 CLI 与网关**

用 Delphi Object Pascal 实现的个人 AI agent，可编译为约 4–5 MB 单二进制，运行时仅依赖 libsqlite3 与 OpenSSL。功能包括命令行助手、约 26 个 LLM provider 目录（三种协议家族，支持 SSE 流式）、工具调用、MCP 客户端与服务端、HTTP 网关、内嵌 Web UI、定时任务、技能系统、记忆检索（FTS5 + 本地向量混合）、子代理分发，以及经 ACP 协议接入 Zed/JetBrains 编辑器。提供 Docker 镜像与 make/Delphi 构建路径，另有 MS-DOS 与 Windows XP 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 ~4–5 MB 二进制，仅依赖 libsqlite3 与 OpenSSL
- 约 26 个 provider 目录，三协议家族 SSE 流式，支持 fallback 链与可选自动路由
- MCP 双向：客户端支持 Stdio/HTTP 与渐进披露，同时可作 MCP server 暴露工具
- 通过 ACP 协议被 Zed、JetBrains IDE 等编辑器驱动

## 适用场景

- 在终端里通过命令行助手执行文件读写、shell、检索等工具调用
- 自托管 HTTP 网关与 Web UI，浏览器内完成 onboarding 与对话
- 作为 ACP agent 接入 Zed/JetBrains 的 agent 面板
- 为 MCP 工具生态提供客户端与可安装的 registry 查询

## 场景标签

`Agent 框架` `AI 助手` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: PasClaw is an ultra-lightweight personal AI agent written in Delphi Object Pascal. It is a Delphi/FPC port inspired 
> L54: **LLM providers** — ~26-entry catalog covering Anthropic Messages, OpenAI Chat Completions, Google Gemini `generate
> L91: **MCP** — both transports. Stdio MCP via spawned subprocess + JSON-RPC over pipes, and Streamable HTTP MCP (handles

## 星数曲线

```mermaid
xychart-beta
    title "FMXExpress/PasClaw 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-12", "2026-12-13", "2026-12-17"]
    y-axis "stars" 66 --> 74
    line [67, 68, 69, 70, 71, 72, 73]
```

2026-11-18 67 → 2026-12-17 73（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `fe4546917d09` · [字段定义](../../DATASET.md)*
