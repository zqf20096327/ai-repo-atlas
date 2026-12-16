# redis/mcp-redis

⭐ 648 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/redis/mcp-redis) · [官网](https://redis.io/docs/latest/integrate/redis-mcp/) · 组织维护

**给 AI agent 提供自然语言管理 Redis 数据的官方 MCP 服务器**

Redis 官方推出的 MCP 服务器，作为自然语言接口供 MCP 客户端中的 AI agent 管理与检索 Redis 数据。工具覆盖 string、hash、list、set、sorted set、pub/sub、streams、JSON 等数据类型，另含向量索引与检索、Redis 文档搜索、服务器信息查询工具。支持 stdio 与 streamable-http 两种传输（后者需 MCP_HTTP_AUTH_TOKEN 鉴权）、EntraID 认证、Redis ACL 权限限制及工具暴露白名单。以 PyPI 包、GitHub 仓库、Docker 镜像三种方式分发。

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

- 覆盖 8 类 Redis 数据结构操作工具及向量搜索
- 支持 stdio 与 streamable-http 传输，远程模式带 token 鉴权
- Redis ACL 限制与 MCP_REDIS_ALLOWED_TOOLS 工具白名单机制
- 提供 PyPI 包、GitHub 源码与官方 Docker 镜像

## 适用场景

- 让 AI agent 通过自然语言存取会话、缓存、流数据
- 在 MCP 客户端中为 agent 提供向量索引与语义检索能力
- 远程部署 MCP 服务器供多客户端通过 HTTP 调用
- 按最小权限原则限制 agent 可用的 Redis 工具集合

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L18: The Redis MCP Server is a **natural language interface** designed for agentic applications to efficiently manage an
> L29: - **Seamless MCP Integration**: Works with any **MCP client** for smooth communication.
> L34: - The Redis MCP Server supports the `stdio` transport (the default) and the `streamable-http` transport for running

## 星数曲线

```mermaid
xychart-beta
    title "redis/mcp-redis 星数(近 10 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 641 --> 650
    line [642, 644, 645, 647, 649, 647, 646, 647, 648, 648]
```

2026-11-17 642 → 2026-12-16 648（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `f8b72be84e87` · [字段定义](../../DATASET.md)*
