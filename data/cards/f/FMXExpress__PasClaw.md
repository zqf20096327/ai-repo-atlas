# FMXExpress/PasClaw

⭐ 70 · Pascal · MIT · 推送 2026-11-29 · [GitHub](https://github.com/FMXExpress/PasClaw) · [官网](https://pasclaw.dev/) · 个人维护

**面向 Delphi/FPC 开发者的 Object Pascal 原生轻量 AI agent 框架**

用 Object Pascal 编写的个人 AI agent，由 picoclaw 移植，提供命令行助手、工具调用、MCP 客户端与服务端、HTTP 网关、OpenAI 兼容 API、嵌入式 Web UI、定时任务、技能系统与频道集成（Discord/Slack/Teams/LINE/WhatsApp 等）。内置约 26 个 LLM 提供商条目、fallback 链与可选 auto-router，支持文件/搜索/记忆/知识库等约 20 种工具，还可作为 ACP agent 被 Zed、JetBrains 等编辑器驱动。可构建为单个约 4–5 MB 原生二进制，仅依赖 libsqlite3 与 OpenSSL，亦可运行于 DOS 与 Windows XP。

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

- 约 26 个 LLM 提供商目录，覆盖 Anthropic/OpenAI/Gemini 三种协议族，SSE 流式输出
- MCP 双向支持：作为客户端接入外部 MCP 服务器，也作为 MCP server 暴露记忆/知识库工具
- SQLite FTS5 BM25 + 本地 MiniLM 向量混合检索的记忆与会话搜索
- fallback 链、每模型回退与确定性离线 auto-router 分流

## 适用场景

- 在 Delphi/Free Pascal 项目中嵌入 AI agent 能力
- 通过 HTTP 网关与 Web UI 在浏览器内使用命令行 agent
- 用 MCP 服务器向 Claude Desktop、Cursor 等客户端暴露记忆与知识库检索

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
    x-axis ["2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-22", "2026-11-26", "2026-11-29", "2026-11-30"]
    y-axis "stars" 63 --> 71
    line [64, 65, 64, 67, 68, 69, 70, 70]
```

2026-10-28 64 → 2026-11-30 70（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2f1298ae0ee0` · [字段定义](../../DATASET.md)*
