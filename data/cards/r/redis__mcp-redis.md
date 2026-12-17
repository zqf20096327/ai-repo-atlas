# redis/mcp-redis

⭐ 648 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/redis/mcp-redis) · [官网](https://redis.io/docs/latest/integrate/redis-mcp/) · 组织维护

**给 AI agent 提供的 Redis 自然语言管理接口（MCP 服务器）**

Redis 官方 MCP 服务器：将 Redis 数据操作封装为 MCP 工具，供 MCP 客户端中的 AI agent 以自然语言方式管理 Redis。工具覆盖 string/hash/list/set/sorted set/pub-sub/streams/JSON，另含向量索引与搜索、服务器信息查询、Redis 文档检索。支持 stdio 与 streamable-http 两种传输（远程模式带 token 认证与 DNS rebinding 防护），可通过 Redis ACL 与工具 allowlist 限制暴露能力。通过 PyPI（uvx）、GitHub 源码或官方 Docker 镜像部署，配置示例覆盖 Claude Desktop、VS Code 等客户端。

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

- 覆盖 8 类 Redis 数据结构操作工具与向量搜索工具
- 支持 stdio 与 streamable-http 传输，远程模式带 token 认证
- MCP_REDIS_ALLOWED_TOOLS 允许白名单控制暴露的工具
- 提供 PyPI 包、GitHub 直装与官方 Docker 镜像（mcp/redis）

## 适用场景

- 让 AI agent 用自然语言存取与检索 Redis 数据
- 为对话系统存储会话/缓存/流式消息
- 通过 agent 执行 Redis 向量索引与相似度搜索
- 远程部署 MCP 服务器供多个客户端接入 Redis

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L17: The Redis MCP Server is a **natural language interface** designed for agentic applications to efficiently manage an
> L28: - **Seamless MCP Integration**: Works with any **MCP client** for smooth communication.

## 星数曲线

```mermaid
xychart-beta
    title "redis/mcp-redis 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 641 --> 650
    line [642, 644, 645, 647, 649, 647, 646, 647, 648, 648]
```

2026-11-18 642 → 2026-12-17 648（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `8429f899c8ab` · [字段定义](../../DATASET.md)*
