# huggingface/hf-mcp-server

⭐ 329 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/huggingface/hf-mcp-server) · [官网](https://huggingface.co/mcp) · 组织维护

**把 LLM 客户端连接到 Hugging Face Hub 与 Gradio 应用的 MCP 服务器**

Hugging Face 官方 MCP 服务器，让 Claude Desktop/claude.ai、Claude Code、Gemini CLI、VSCode、Cursor 等客户端通过 MCP 协议访问 Hub API、搜索端点及数千个 Gradio 应用。工具按 token 权限自动启用：匿名只读发现，认证后开放写入、仓库创建与 Jobs/Sandbox；支持 STDIO 与 StreamableHTTP 两种传输，提供 ?bouquet 参数选择工具集（含 53 个类型化函数的 PTC 工具集），并自带 /metrics 管理页面查看状态与调用指标。本地可通过 npx 或 docker 运行。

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

- STDIO 与 StreamableHTTP（Stateless JSON 模式）两种传输
- 工具按 token scopes 动态启用，匿名只读、认证可写
- ?bouquet=ptc 提供 53 个类型化函数、hf:// URI 关联结果
- 自带管理 Web 界面：Skills/Events 活动、PTC 用量统计

## 适用场景

- 在 Claude Desktop 或 Cursor 中检索和操作 Hugging Face 仓库与数据集
- 让编码类 LLM 客户端调用 HF Jobs 与 Sandbox 工具
- 自托管 MCP 服务器并按 bouquet 定制暴露的工具集

## 场景标签

`模型网关` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: Welcome to the official Hugging Face MCP Server 🤗. Connect your LLM to the Hugging Face Hub and thousands of Gradio 
> L80:  - (`/mcp`) MCP Implementations of Hub API and Search endpoints for integration with MCP Servers.
> L87: - STDIO

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/hf-mcp-server 星数(近 14 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-05"]
    y-axis "stars" 306 --> 331
    line [312, 308, 314, 316, 317, 319, 321, 322, 323, 325, 324, 325, 326, 329]
```

2026-11-02 312 → 2026-12-05 329（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `643c799fdb4a` · [字段定义](../../DATASET.md)*
