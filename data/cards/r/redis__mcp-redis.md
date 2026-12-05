# redis/mcp-redis

⭐ 649 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/redis/mcp-redis) · [官网](https://redis.io/docs/latest/integrate/redis-mcp/) · 组织维护

**Redis 官方 MCP 服务器：让 AI agent 用自然语言管理检索 Redis 数据**

Redis 官方维护的 MCP 服务器，为 agentic 应用提供操作 Redis 的自然语言接口。工具覆盖 string/hash/list/set/sorted set/pub-sub/streams/JSON 等数据类型，另含向量索引与检索、Redis 文档搜索、服务器信息查询。默认 stdio 传输，可选 streamable-http 以远程服务运行（带 token 鉴权、DNS rebinding 防护）。支持工具白名单（MCP_REDIS_ALLOWED_TOOLS）与 Redis ACL 限权。以 PyPI 包、GitHub 源码和 Docker 镜像分发，MIT 许可。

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

- 覆盖 8 类 Redis 数据结构的 MCP 工具，含向量索引与检索
- 支持 stdio 与 streamable-http 两种传输，远程模式带 token 鉴权
- 工具白名单机制控制暴露面，配合 Redis ACL 限权
- PyPI/GitHub/Docker 三种分发方式，MIT 许可

## 适用场景

- 让 Claude Desktop 等 MCP 客户端用自然语言读写 Redis 数据
- 为 AI agent 提供会话存储、缓存、向量搜索等 Redis 操作能力
- 以远程 HTTP 服务方式给多个客户端共用 Redis MCP 工具
- 通过工具白名单和 ACL 用户限制 agent 的操作范围

## 场景标签

 · 领域:数据库/AI 基础设施

## 证据(README 行号)

> L18: The Redis MCP Server is a **natural language interface** designed for agentic applications to efficiently manage an
> L29: - **Seamless MCP Integration**: Works with any **MCP client** for smooth communication.
> L34: - The Redis MCP Server supports the `stdio` transport (the default) and the `streamable-http` transport for running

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `d8d16a4e65f4` · [字段定义](../../DATASET.md)*
