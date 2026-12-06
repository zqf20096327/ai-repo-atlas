# PaddleHQ/paddle-mcp-server

⭐ 50 · TypeScript · Apache-2.0 · 推送 2026-11-13 · [GitHub](https://github.com/PaddleHQ/paddle-mcp-server) · [官网](https://developer.paddle.com/) · 组织维护

**让 AI 助手通过 MCP 操作 Paddle Billing 的服务器**

Paddle Billing 的 Model Context Protocol 服务器，为 LLM 与 AI agent 提供与 Paddle API 交互的工具，覆盖产品目录、价格、折扣、客户、交易、订阅、报告、模拟与通知等操作，工具可按 all/read-only/non-destructive 或指定名称过滤。通过 npx 在 Claude Desktop、Cursor、Windsurf 等 MCP 客户端中配置运行，需 Paddle API key，支持 sandbox/production 环境。README 声明该本地服务器已弃用，官方转向远程托管服务，不再更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供与 Paddle API 近乎对等的 MCP 工具集（目录/交易/订阅/报告等）
- 工具过滤机制：all、read-only、non-destructive 或指定工具名
- 支持 npx 一键安装（Cursor/VS Code）与命令行参数、环境变量三种配置方式
- 提供 MCP Inspector 调试路径与本地构建开发流程

## 适用场景

- 在对话中直接管理 Paddle 产品目录与订阅
- 让 AI 助手排查计费与订单问题
- 生成财务报告用于经营分析
- 借助 AI 加速 Paddle 集成的实现与测试

## 场景标签

 · 领域:支付/开发者工具

## 证据(README 行号)

> L15: This is a Model Context Protocol (MCP) server that provides LLMs and AI agents with tools for interacting with the 
> L27: The MCP server has near parity with the Paddle API, allowing AI assistants and agents to:
> L4: > **This MCP server is deprecated.** The Paddle MCP server is now a hosted, remote service. This local server won't 

## 星数曲线

```mermaid
xychart-beta
    title "PaddleHQ/paddle-mcp-server 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-06"]
    y-axis "stars" 48 --> 51
    line [49, 50, 50]
```

2026-11-06 49 → 2026-12-06 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `18087117668e` · [字段定义](../../DATASET.md)*
