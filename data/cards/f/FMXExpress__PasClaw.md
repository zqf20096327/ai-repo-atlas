# FMXExpress/PasClaw

⭐ 70 · Pascal · MIT · 推送 2026-12-06 · [GitHub](https://github.com/FMXExpress/PasClaw) · [官网](https://pasclaw.dev/) · 个人维护

**面向 Delphi/FPC 开发者的 Object Pascal AI agent 框架**

PasClaw 是以 Object Pascal 编写的个人 AI agent，提供命令行助手、工具调用、MCP 集成、HTTP 网关、OpenAI 兼容 API、内嵌 Web UI、定时任务、技能与渠道集成。内置约 26 个 provider 目录、fallback 链与可选 auto-router 分流；工具覆盖沙箱文件读写、shell、网页搜索/抓取、记忆与知识库检索、子 agent 派生等。支持 Docker 运行，或用 FPC 编译约 4-5 MB 原生二进制（依赖 libsqlite3 与 OpenSSL），也可在 DOS 与 Windows XP 上运行。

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

- 内置约 26 条目的 LLM provider 目录，覆盖 Anthropic、OpenAI、Gemini 三类协议及兼容端点
- MCP 双传输（stdio + Streamable HTTP），可作 MCP client 也可作 MCP server
- 内置工具集：沙箱文件系统、shell_exec、6 源 web_search、BM25+本地向量混合记忆检索
- fallback 链与可选 auto-router 将简单轮次路由到更便宜的 easy 模型

## 适用场景

- 在 Delphi/Free Pascal 项目中嵌入 agent 与工具调用能力
- 通过 Web UI 或 CLI 以本地配置的 provider 进行 agent 对话与文件操作
- 作为 MCP 服务器向 Claude Desktop、Cursor 等客户端暴露记忆/知识库检索工具

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: PasClaw is an ultra-lightweight personal AI agent written in Delphi Object Pascal. It is a Delphi/FPC port inspired 
> L54: **LLM providers** — ~26-entry catalog covering Anthropic Messages, OpenAI Chat Completions, Google Gemini `generate
> L91: **MCP** — both transports. Stdio MCP via spawned subprocess + JSON-RPC over pipes, and Streamable HTTP MCP (handles

## 星数曲线

```mermaid
xychart-beta
    title "FMXExpress/PasClaw 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-07"]
    y-axis "stars" 63 --> 71
    line [64, 67, 68, 69, 70, 70]
```

2026-11-07 64 → 2026-12-07 70（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2f11c93233e4` · [字段定义](../../DATASET.md)*
