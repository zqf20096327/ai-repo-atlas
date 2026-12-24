# huggingface/hf-mcp-server

⭐ 332 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/huggingface/hf-mcp-server) · [官网](https://huggingface.co/mcp) · 组织维护

**将 LLM 客户端接入 Hugging Face Hub 的官方 MCP 服务器**

Hugging Face 官方 MCP Server，让 Claude Desktop/Code、Gemini CLI、VSCode、Cursor 等 MCP 客户端连接 Hugging Face Hub 与 Gradio 应用。支持 STDIO 与 StreamableHTTP 两种传输，工具按 token 权限自动启用（匿名只读，认证 token 可写、建仓、运行 Jobs/Sandbox）；提供 bouquet 工具集配置（如 53 个类型化函数的 PTC 档），本地可用 npx 或 docker 运行，附带管理 Web 界面展示服务器状态、Skills/Events 活动指标，支持环境变量配置超时、主机白名单等。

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

- 官方支持 Claude Desktop、Claude Code、Gemini CLI、VSCode、Cursor 接入
- STDIO 与 StreamableHTTP（Stateless JSON）双传输，默认端口 3000
- 工具按 token 权限与作用域自动启用，?bouquet=ptc 提供 53 个类型化函数
- 管理界面提供 /metrics 状态与 MCP 方法指标、MCP Events（SEP-3415）轮询接口

## 适用场景

- 在 Claude Code 或 Cursor 中搜索和读取 Hugging Face Hub 上的模型与数据集
- 通过认证 token 在对话中创建仓库、部署 Space、管理 Jobs
- 本地 docker 部署 MCP 服务器供团队 HTTP 客户端接入

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Welcome to the official Hugging Face MCP Server 🤗. Connect your LLM to the Hugging Face Hub and thousands of Gradio 
> L69: Once installed, built-in tools are automatically enabled based on your token's permissions and scopes (anonymous ca
> L85: The following transports are supported:

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/hf-mcp-server 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-24"]
    y-axis "stars" 323 --> 333
    line [325, 324, 325, 326, 329, 331, 330, 331, 332, 332]
```

2026-11-25 325 → 2026-12-24 332（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3c82222fe0ec` · [字段定义](../../DATASET.md)*
