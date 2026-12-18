# FMXExpress/PasClaw

⭐ 73 · Pascal · MIT · 推送 2026-12-17 · [GitHub](https://github.com/FMXExpress/PasClaw) · [官网](https://pasclaw.dev/) · 个人维护

**Object Pascal 编写的轻量本地 AI agent 运行框架**

用 Delphi Object Pascal 编写的个人 AI agent 框架，灵感来自 picoclaw，包含命令行助手、工具调用、MCP 客户端与服务端、HTTP 网关、OpenAI 兼容 API、内嵌 Web UI、定时任务与技能系统。内置约 26 个 provider 目录（三大协议族加 OpenAI 兼容通道）、fallback 链与可选自动路由；提供沙盒文件、shell、网页搜索/抓取、记忆与知识库检索等工具，只依赖 SQLite 与 OpenSSL，可编译出约 4–5 MB 的单一二进制，并支持 Docker 运行及 DOS/Windows XP 构建。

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

- 约 26 个 LLM provider 目录，覆盖 Anthropic/OpenAI/Gemini 三协议与 OpenAI 兼容通道
- MCP 双向支持：作为客户端接入外部工具，也作为服务端暴露记忆/知识库工具
- fallback 链与基于结构化打分的确定性自动路由（opt-in）
- 单一 4–5 MB 二进制，无编译外运行时依赖（SQLite/OpenSSL 除外），支持 DOS 与 Windows XP

## 适用场景

- 在自有工具链中用 Pascal 构建带工具调用的 AI agent
- 通过 MCP 将本地记忆与知识库暴露给 Claude Desktop、Cursor 等 MCP 客户端
- 在网关上统一管理多 provider 与 fallback 模型链
- 在老旧系统（DOS/Windows XP）环境下运行 agent 前端

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: PasClaw is an ultra-lightweight personal AI agent written in Delphi Object Pascal. It is a Delphi/FPC port inspired 
> L54: **LLM providers** — ~26-entry catalog covering Anthropic Messages, OpenAI Chat Completions, Google Gemini `generate
> L91: **MCP** — both transports. Stdio MCP via spawned subprocess + JSON-RPC over pipes, and Streamable HTTP MCP (handles

## 星数曲线

```mermaid
xychart-beta
    title "FMXExpress/PasClaw 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18"]
    y-axis "stars" 66 --> 74
    line [67, 68, 69, 70, 71, 72, 73, 73]
```

2026-11-19 67 → 2026-12-18 73（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5c9008349cf7` · [字段定义](../../DATASET.md)*
