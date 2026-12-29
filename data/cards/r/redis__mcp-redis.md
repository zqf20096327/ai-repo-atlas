# redis/mcp-redis

⭐ 654 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/redis/mcp-redis) · [官网](https://redis.io/docs/latest/integrate/redis-mcp/) · 组织维护

**给 AI Agent 提供自然语言管理 Redis 数据的官方 MCP 服务器**

Redis 官方维护的 MCP Server，为 agentic 应用提供以自然语言管理 Redis 数据的接口：覆盖 string、hash、list、set、sorted set、pub/sub、streams、JSON 等数据类型的读写工具，另含向量索引与检索、文档搜索、服务器信息查询工具。支持 stdio（默认）与 streamable-http 两种传输方式，远程模式提供共享 token 与 JWT 校验认证，原生支持 EntraID 认证。以 PyPI 包、GitHub 源码和官方 Docker 镜像分发，需连接到已有 Redis 实例运行。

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

- 覆盖 hash/list/set/sorted set/streams/JSON 的完整 Redis 数据工具集
- 向量索引管理与向量检索工具
- stdio 与 streamable-http 双传输，远程模式支持 token 与 JWT 认证
- 支持 stdio（默认）与 streamable-http 两种传输方式

## 适用场景

- 让 Claude Desktop 等 MCP 客户端用自然语言存取 Redis 数据
- 在 agentic 工作流中管理 Redis 中的缓存、会话、流与向量数据

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L17: The Redis MCP Server is a **natural language interface** designed for agentic applications to efficiently manage an
> L28: - **Seamless MCP Integration**: Works with any **MCP client** for smooth communication.

## 星数曲线

```mermaid
xychart-beta
    title "redis/mcp-redis 星数(近 13 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-29"]
    y-axis "stars" 643 --> 655
    line [644, 645, 647, 649, 647, 646, 647, 648, 651, 652, 653, 654, 654]
```

2026-11-30 644 → 2026-12-29 654（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ac70b07f51bd` · [字段定义](../../DATASET.md)*
