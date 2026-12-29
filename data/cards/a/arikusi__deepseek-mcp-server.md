# arikusi/deepseek-mcp-server

⭐ 28 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/arikusi/deepseek-mcp-server) · [官网](https://mcp.tahirl.com) · 个人维护

**让 MCP 客户端接入 DeepSeek 模型的服务器**

将 DeepSeek V4.1（deepseek-flash 与 deepseek-v4-pro，1M 上下文）封装为 MCP 服务器，向 Claude Code、Gemini CLI、Cursor 等 MCP 兼容客户端暴露 deepseek_chat、deepseek_fim、deepseek_sessions 工具与 3 个资源。支持多轮会话、思考模式、最多 128 个工具定义的 function calling、JSON Schema 校验输出、峰值/低谷费率成本追踪。可通过托管端点免安装使用（BYOK），也可经 npm 全局安装或源码构建，提供 Dockerfile 与 HTTP 传输自托管。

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

- 以 MCP 工具形式暴露 DeepSeek 聊天、FIM 补全与会话管理
- function calling 支持最多 128 个工具定义与多轮工具结果回传
- JSON Schema 输出校验，带有限修复重试与 ReDoS 时间上限
- 按峰值/低谷费率与缓存命中拆分计算成本

## 适用场景

- 在 Claude Code 或 Gemini CLI 中直接调用 DeepSeek 模型
- 让 MCP 客户端获得结构化 JSON 输出能力
- 为代码编辑器客户端配置 FIM 代码补全
- 追踪团队调用 DeepSeek 的 token 与费用明细

## 场景标签

`代码生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  MCP server for DeepSeek (deepseek-flash and deepseek-v4-pro, 1M context) with multi-turn sessions, function calling
> L15:  Compatible with Claude Code, Gemini CLI, Cursor, Windsurf, and any MCP-compatible client.
> L91: * **MCP Compatible**: Works with any MCP-compatible CLI (Claude Code, Gemini CLI, etc.)

## 星数曲线

```mermaid
xychart-beta
    title "arikusi/deepseek-mcp-server 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-09", "2026-12-29"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-30 27 → 2026-12-29 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `dd889b302046` · [字段定义](../../DATASET.md)*
