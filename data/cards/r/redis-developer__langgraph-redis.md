# redis-developer/langgraph-redis

⭐ 246 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/redis-developer/langgraph-redis) · [官网](http://redis-developer.github.io/langgraph-redis/) · 组织维护

**为 LangGraph Agent 提供基于 Redis 的记忆与检查点存储库**

redis-developer 维护的 Python 库，为 LangGraph 提供 Redis 实现，含三部分：Checkpoint Saver（同步/异步/shallow 变体）持久化 Agent 状态、Redis Store（带可选向量搜索的键值存储）、LangChain Agent 中间件（语义缓存、工具结果缓存、会话记忆、语义路由）。要求 Redis 8.0+ 或 Redis Stack（含 RedisJSON/RediSearch 模块），支持 TTL 过期与固定线程，pip 安装，示例经 Docker Compose 运行。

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

- 同步/异步/shallow 三种 Redis Checkpoint Saver 实现
- 基于 Redis TTL 的检查点自动过期与固定（移除 TTL）
- 四种中间件：语义缓存、工具结果缓存、会话记忆、语义路由
- Store 支持可选向量嵌入的相似性搜索

## 适用场景

- 为 LangGraph Agent 添加跨线程持久化记忆
- 缓存 LLM 响应与工具调用结果以减少开销
- 管理检查点存储的生命周期与过期策略

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: This repository contains Redis implementations for LangGraph, providing both Checkpoint Savers and Stores functiona
> L23: 3. **Redis Middleware**: LangChain agent middleware for semantic caching, tool caching, and conversation memory
> L190: Redis middleware provides semantic caching, tool result caching, conversation memory, and semantic routing for Lan

## 星数曲线

```mermaid
xychart-beta
    title "redis-developer/langgraph-redis 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-26", "2026-11-29"]
    y-axis "stars" 239 --> 247
    line [240, 241, 242, 240, 243, 244, 246, 246]
```

2026-10-27 240 → 2026-11-29 246（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `a5087f9a0253` · [字段定义](../../DATASET.md)*
