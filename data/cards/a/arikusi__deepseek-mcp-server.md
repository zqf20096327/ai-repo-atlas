# arikusi/deepseek-mcp-server

⭐ 28 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/arikusi/deepseek-mcp-server) · [官网](https://mcp.tahirl.com) · 个人维护

**给 MCP 客户端接入 DeepSeek 模型的 MCP 服务器**

以 TypeScript 编写的 MCP 服务器，向 Claude Code、Gemini CLI、Cursor 等 MCP 兼容客户端暴露 deepseek_chat、deepseek_fim、deepseek_sessions 三个工具与 3 个资源。支持多轮会话（内存 session 存储）、思考模式、函数调用（最多 128 个工具定义）、JSON Schema 校验输出（带修复重试与 ReDoS 防护）、模型回退与熔断、峰谷费率成本追踪。提供托管端点（BYOK 免安装）与本地 npx/stdio、HTTP、Docker 多种运行方式，需 DeepSeek API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- deepseek_chat/deepseek_fim/deepseek_sessions 三个 MCP 工具与 models/config/usage 三个资源
- JSON Schema 校验输出，带修复重试与正则 ReDoS 防护
- 峰谷费率缓存命中/未命中成本追踪与模型回退熔断
- 托管端点 BYOK 免安装，本地支持 stdio/HTTP/Docker

## 适用场景

- 在 Claude Code 或 Gemini CLI 中通过 MCP 调用 DeepSeek 对话与思考模式
- 用 FIM 工具做代码补全
- 需要结构化 JSON 输出并按 schema 校验的模型集成
- 按峰谷费率追踪团队 DeepSeek API 用量成本

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  MCP server for DeepSeek (deepseek-flash and deepseek-v4-pro, 1M context) with multi-turn sessions, function calling
> L15:  Compatible with Claude Code, Gemini CLI, Cursor, Windsurf, and any MCP-compatible client.
> L76: - **Function Calling**: OpenAI-compatible tool use with up to 128 tool definitions

## 星数曲线

```mermaid
xychart-beta
    title "arikusi/deepseek-mcp-server 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-09", "2026-12-20"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-21 26 → 2026-12-20 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `bad32e37e811` · [字段定义](../../DATASET.md)*
