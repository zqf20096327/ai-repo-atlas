# redis-developer/langgraph-redis

⭐ 247 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/redis-developer/langgraph-redis) · [官网](http://redis-developer.github.io/langgraph-redis/) · 组织维护

**为 LangGraph 提供 Redis 持久化与缓存的组件库**

面向使用 LangGraph 构建 agent 的开发者，提供 Redis 实现的三类组件：Checkpoint Saver 保存与恢复检查点（含同步/异步/浅存实现）、支持向量检索的 Store 键值存储、以及 LangChain agent 中间件（语义缓存、工具结果缓存、会话记忆、语义路由）。运行需 Redis 8.0+（内置 RedisJSON/RediSearch 模块）或 Redis Stack；TTL 配置可自动清理过期检查点。MIT 许可，PyPI 安装。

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

- Redis Checkpoint Saver：同步/异步/浅存三种实现，需先调用 .setup() 建索引
- Redis Store 支持 key-value 存储与可选向量相似性检索
- LangChain agent 中间件：语义缓存、工具结果缓存、会话记忆、语义路由
- 基于 Redis 原生 TTL/PERSIST 的检查点过期与钉住机制

## 适用场景

- 为 LangGraph agent 添加跨线程持久化记忆
- 用语义缓存降低 LLM 调用成本与延迟
- 缓存昂贵的工具调用结果并按元数据控制可缓存性
- 用向量检索做会话历史的相关性召回

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: This repository contains Redis implementations for LangGraph, providing both Checkpoint Savers and Stores functiona
> L21: 1. **Redis Checkpoint Savers**: Implementations for storing and managing checkpoints using Redis
> L192: Redis middleware provides semantic caching, tool result caching, conversation memory, and semantic routing for Lan

## 星数曲线

```mermaid
xychart-beta
    title "redis-developer/langgraph-redis 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-09", "2026-12-23"]
    y-axis "stars" 243 --> 248
    line [244, 246, 247, 247]
```

2026-11-24 244 → 2026-12-23 247（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `dfdf7baea588` · [字段定义](../../DATASET.md)*
