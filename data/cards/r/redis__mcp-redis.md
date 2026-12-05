# redis/mcp-redis

⭐ 649 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/redis/mcp-redis) · [官网](https://redis.io/docs/latest/integrate/redis-mcp/) · 组织维护

**给 AI agent 提供自然语言管理 Redis 数据的 MCP 服务器**

Redis 官方 MCP 服务器，为 agentic 应用提供自然语言接口以管理和检索 Redis 数据。提供覆盖 string、hash、list、set、sorted set、pub/sub、streams、JSON 文档的工具集，另含向量索引与向量搜索、Redis 文档搜索、数据库信息查询等附加工具。支持 stdio 传输（streamable-http 待加入），支持 EntraID 认证与 Redis ACL，可通过 MCP_REDIS_ALLOWED_TOOLS 白名单限制暴露的工具。以 PyPI 包、GitHub 源码及 Docker 镜像形式分发，可配置到 Claude Desktop 等 MCP 客户端。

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

- 覆盖 Redis 全部主要数据结构的 MCP 工具集（含 pub/sub 与 streams 消费组）
- 向量索引管理与向量搜索工具
- 工具白名单 MCP_REDIS_ALLOWED_TOOLS 与 Redis ACL 组合控制权限
- 支持 uvx 直接运行、pip 安装、git 源码与官方 Docker 镜像

## 适用场景

- 让 AI agent 用自然语言读写和检索 Redis 中的数据
- 为 agent 应用存储会话、缓存与向量嵌入
- 通过工具白名单与 ACL 限制 agent 可执行的操作范围

## 场景标签

 · 领域:数据库/AI 基础设施

## 证据(README 行号)

> L18: The Redis MCP Server is a **natural language interface** designed for agentic applications to efficiently manage an
> L29: - **Seamless MCP Integration**: Works with any **MCP client** for smooth communication.
> L34: - The Redis MCP Server supports the `stdio` transport. Support to the `stremable-http` transport will be added in t

## 星数曲线

```mermaid
xychart-beta
    title "redis/mcp-redis 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-19", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 639 --> 650
    line [641, 640, 641, 642, 644, 645, 647, 649, 649]
```

2026-11-02 641 → 2026-12-05 649（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `fe64406f2acb` · [字段定义](../../DATASET.md)*
