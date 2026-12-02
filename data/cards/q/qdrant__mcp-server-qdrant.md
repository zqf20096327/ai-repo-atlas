# qdrant/mcp-server-qdrant

⭐ 1,581 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/qdrant/mcp-server-qdrant) · [官网](https://qdrant.tech) · 组织维护

**给 MCP 客户端提供 Qdrant 语义记忆存取的官方服务器**

Qdrant 官方实现的 Model Context Protocol 服务器，在 Qdrant 向量数据库之上提供语义记忆层：通过 qdrant-store 与 qdrant-find 两个工具存取信息，供任意 MCP 兼容客户端调用。基于 FastMCP 构建，支持 stdio/SSE/streamable-http 三种传输协议，嵌入默认使用 fastembed 的 all-MiniLM-L6-v2 模型；连接方式支持远程 QDRANT_URL 或本地 QDRANT_LOCAL_PATH。可通过 uvx 运行、Docker 构建或 Smithery 安装，README 给出 Claude Desktop、Cursor/Windsurf、Claude Code、VS Code 的接入配置示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 qdrant-store/qdrant-find 两个 MCP 工具做语义记忆存取
- 支持 stdio/SSE/streamable-http 三种传输协议
- 支持远程 Qdrant 服务器与本地数据库路径两种连接方式
- 可自定义工具描述，改造为代码语义检索工具

## 适用场景

- 为 Claude Desktop 等 MCP 客户端添加长期语义记忆
- 在 Cursor/Windsurf 中按自然语言检索代码片段
- 在 Claude Code 中对现有代码库做语义搜索

## 场景标签

`语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: This repository is an example of how to create a MCP server for Qdrant, a vector search engine.
> L14: An official Model Context Protocol server for keeping and retrieving memories in the Qdrant vector search engine.
> L15: It acts as a semantic memory layer on top of the Qdrant database.

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/mcp-server-qdrant 星数(近 18 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 1551 --> 1583
    line [1560, 1561, 1562, 1553, 1565, 1567, 1568, 1570, 1571, 1572, 1573, 1575, 1577, 1578, 1579, 1578, 1580, 1581]
```

2026-10-30 1,560 → 2026-12-02 1,581（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `73465737f475` · [字段定义](../../DATASET.md)*
