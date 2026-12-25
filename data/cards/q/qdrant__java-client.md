# qdrant/java-client

⭐ 101 · Java · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/qdrant/java-client) · [官网](https://qdrant.github.io/java-client) · 组织维护

**Qdrant 向量数据库的官方 Java 客户端库**

面向 Java 开发者提供的 Qdrant 向量搜索引擎客户端库，封装了底层 gRPC 交互并附带工具方法与重载。支持创建集合（配置向量维度与距离度量）、插入向量、按相似度检索以及带过滤条件的相似检索；客户端实现 AutoCloseable，方法返回 ListenableFuture<T>，支持 TLS 证书校验与 API key 认证。需 Java 8 以上，通过 Maven/Gradle/SBT 引入依赖使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 gRPC 交互并提供工具方法与重载
- 支持集合创建、向量插入、相似检索与过滤条件检索
- 支持 TLS 与 API key 认证配置
- 方法返回 ListenableFuture<T>，客户端实现 AutoCloseable

## 适用场景

- 在 Java 应用中接入 Qdrant 向量数据库
- 为向量检索应用实现相似向量搜索与条件过滤
- 管理向量集合的创建与向量写入

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L6:  Java library for the Qdrant vector search engine.
> L16: Java client library with handy utility methods and overloads for interfacing with Qdrant.
> L68: Internally, the high-level client uses a low-level gRPC client to interact with

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/java-client 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-25"]
    y-axis "stars" 99 --> 102
    line [100, 101, 101]
```

2026-11-26 100 → 2026-12-25 101（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `970dba2fda32` · [字段定义](../../DATASET.md)*
