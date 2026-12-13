# redis-developer/langgraph-redis

⭐ 247 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/redis-developer/langgraph-redis) · [官网](http://redis-developer.github.io/langgraph-redis/) · 组织维护

**为 LangGraph 提供 Redis 持久化的 checkpoint 与 store 库**

LangGraph 的 Redis 实现库，包含三部分：Checkpointer 用于将 agent 运行状态检查点存入 Redis 并支持 TTL 过期与永久固定；Store 提供带可选向量检索的键值存储；Middleware 为 LangChain agent 提供语义缓存、工具结果缓存、会话记忆与语义路由，并可按元数据规则控制工具调用是否可缓存。通过 pip 安装，要求 Redis 8.0+ 或 Redis Stack（RedisJSON/RediSearch 模块），首次使用需调用 setup() 创建索引。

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

- Redis Checkpoint Savers 支持 TTL 过期、TTL 移除固定线程与浅层（仅存最新检查点）实现
- Redis Stores 提供键值存储与可选向量相似度检索
- Middleware 提供 LLM 响应语义缓存与基于元数据优先级链的工具缓存控制
- 支持异步实现与 Azure Managed Redis / Redis Enterprise 代理层配置

## 适用场景

- 为 LangGraph agent 添加跨线程持久化记忆
- 缓存 LLM 响应和工具执行结果以减少重复开销
- 需要检查点自动过期清理但保留关键线程的场景
- 在 Azure 托管 Redis 上运行 LangGraph 持久化

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: This repository contains Redis implementations for LangGraph, providing both Checkpoint Savers and Stores functiona
> L21: 1. **Redis Checkpoint Savers**: Implementations for storing and managing checkpoints using Redis
> L23: 3. **Redis Middleware**: LangChain agent middleware for semantic caching, tool caching, and conversation memory

## 星数曲线

```mermaid
xychart-beta
    title "redis-developer/langgraph-redis 星数(近 4 点)"
    x-axis ["2026-11-14", "2026-11-26", "2026-12-09", "2026-12-13"]
    y-axis "stars" 243 --> 248
    line [244, 246, 247, 247]
```

2026-11-14 244 → 2026-12-13 247（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `30059879ca72` · [字段定义](../../DATASET.md)*
