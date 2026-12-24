# noditlabs/nodit-mcp-server

⭐ 23 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/noditlabs/nodit-mcp-server) · [官网](https://nodit.io) · 组织维护

**让 AI agent 通过 MCP 查询 Nodit 多链区块链数据的**

基于 TypeScript/Node.js 的 MCP 服务器，将 Nodit 的 Node API、Web3 Data API、Aptos GraphQL 索引与 Webhook/Multichain API 封装为 9 个 LLM 可调用工具，按列类别、列操作、取规格、调用的模块化步骤组织以降低 token 消耗。通过 JSON-RPC over stdio 通信，支持 npx 本地运行或远程 SSE 端点接入，提供 Cursor、Claude Desktop、Claude CLI/Web 的配置示例。使用需注册获取 Nodit API Key；当前仅支持 stdio 通信。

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

- 9 个 MCP 工具按发现→规格→调用的模块化步骤封装 Nodit Web3 API
- 支持 19+ 条 EVM 兼容与非 EVM 链的规范化数据访问
- 本地 stdio 与远程 SSE 端点两种接入方式
- 提供 Cursor / Claude Desktop / Claude CLI/Web 配置指引

## 适用场景

- 让 AI agent 用自然语言查询多链钱包活动与代币转移
- 在对话中分析合约交互与近期区块数据
- 基于链上数据生成钱包日报或开发 Web3 DApp 代码

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: A Model Context Protocol (MCP) server that connects AI agents and developers to structured, context-ready blockchain
> L31: Nodit MCP Server provides tools enabling AI agents to dynamically discover, understand, and interact with Nodit's W
> L56: Nodit MCP Server communicates using the standard JSON-RPC over stdio protocol, following the Model Context Protocol

## 星数曲线

```mermaid
xychart-beta
    title "noditlabs/nodit-mcp-server 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-25 23 → 2026-12-24 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b7dc2fae1f36` · [字段定义](../../DATASET.md)*
