# qdrant/java-client

⭐ 101 · Java · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/qdrant/java-client) · [官网](https://qdrant.github.io/java-client) · 组织维护

**Qdrant 向量数据库的官方 Java 客户端库**

Qdrant 官方提供的 Java 客户端库，封装 gRPC 交互并提供工具方法与构造重载。支持创建客户端（含 TLS 证书验证与 API key 认证）、集合管理（创建集合、设置向量维度与距离度量）、向量插入、相似向量搜索及带过滤条件的搜索，方法返回 ListenableFuture，实现 AutoCloseable。要求 Java 8 及以上，通过 Maven/Gradle/SBT 引入依赖使用。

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

- 官方 Java 客户端，基于底层 gRPC 通信并封装高层接口
- 支持 TLS 与 API key 认证的客户端配置
- 支持集合创建、向量插入、相似搜索与条件过滤搜索
- 提供 Maven/Gradle/SBT 三种依赖引入方式

## 适用场景

- 在 Java 应用中接入 Qdrant 进行向量存储与检索
- 构建语义搜索或相似度匹配服务
- 管理向量集合并执行带过滤条件的查询

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L14: # Qdrant Java Client
> L16: Java client library with handy utility methods and overloads for interfacing with Qdrant.
> L68: Internally, the high-level client uses a low-level gRPC client to interact with

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/java-client 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-12-21"]
    y-axis "stars" 99 --> 102
    line [100, 101, 101]
```

2026-11-22 100 → 2026-12-21 101（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0770c9f809c8` · [字段定义](../../DATASET.md)*
