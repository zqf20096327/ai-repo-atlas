# huggingface/hf-mcp-server

⭐ 335 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/huggingface/hf-mcp-server) · [官网](https://huggingface.co/mcp) · 组织维护

**将 LLM 客户端接入 HF Hub 与 Gradio 应用的官方 MCP 服务器**

Hugging Face 官方 MCP Server，把 LLM 客户端连接到 Hugging Face Hub 与数千个 Gradio AI 应用。提供 Hub API 与搜索端点的 MCP 实现，支持 STDIO 与 StreamableHTTP 两种传输；工具按 token 权限自动启用（匿名只读发现，认证后获得写入、仓库创建与 Jobs/Sandbox 工具），提供 openai 与 ptc（53 个类型化函数）等 bouquet 配置，并带 /metrics 管理界面、Skills/Events 活动面板与 MCP Events 接口。可通过 Claude Desktop、Claude Code、Gemini CLI、VSCode、Cursor 等客户端安装，也可 npx 或 docker 本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 STDIO 与 StreamableHTTP（无状态 JSON 模式）两种传输
- 工具按 token 权限/scope 自动启用，匿名只读
- ?bouquet=ptc 提供 53 个类型化函数的程序化工具调用工具集
- 内置 /metrics 管理界面与 Skills/Events 活动面板

## 适用场景

- 在 Claude Desktop/Code 等客户端中读写 Hugging Face Hub 仓库
- 让 LLM 客户端发现并调用 Gradio Spaces 应用
- 本地部署 MCP 服务器并按 token 权限控制工具可见性

## 场景标签

 · 领域:LLM 基础设施/MCP 工具接入

## 证据(README 行号)

> L1: # Hugging Face Official MCP Server
> L3: Welcome to the official Hugging Face MCP Server 🤗. Connect your LLM to the Hugging Face Hub and thousands of Gradio 
> L84:  - (`/mcp`) MCP Implementations of Hub API and Search endpoints for integration with MCP Servers.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/hf-mcp-server 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 325 --> 336
    line [326, 329, 331, 330, 331, 332, 333, 335, 335]
```

2026-12-03 326 → 2027-01-02 335（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0ba4a66d8fe8` · [字段定义](../../DATASET.md)*
