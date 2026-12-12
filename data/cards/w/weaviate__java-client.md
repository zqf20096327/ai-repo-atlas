# weaviate/java-client

⭐ 34 · Java · BSD-3-Clause · 推送 2026-12-10 · [GitHub](https://github.com/weaviate/java-client) · 组织维护

**Java 开发者连接 Weaviate 向量数据库的官方客户端**

Weaviate 官方 Java 客户端（artifactId: client6），通过 Maven 依赖引入，用于连接本地或 Weaviate Cloud 实例，执行集合管理、数据插入（单条与批量）、向量嵌入读写及语义/混合/BM25 查询。API 采用 Tucked Builder 模式以 lambda 表达式构造查询并支持自动补全；提供 CollectionHandle 线程安全句柄、泛型属性类型与内置 ORM；支持 API Key、密码、客户端凭证等多种认证方式。要求服务端至少 v1.32，Java 9+ 需添加 JVM 反射开放参数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持连接本地实例与 Weaviate Cloud 集群的便捷方法
- Tucked Builder 模式构造 nearVector/hybrid 等查询
- Vectors 容器类型支持 1 维与 2 维（ColBERT 类）向量嵌入
- API Key / 密码 / 客户端凭证 / bearer token 四种认证方式

## 适用场景

- 在 Java 应用中读写 Weaviate 集合并执行语义检索
- 构建基于向量数据库的检索类应用后端
- 向 Weaviate Cloud 集群认证并管理数据

## 场景标签

`向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Official Weaviate Java Client.
> L8: > `client6` does not support many of the legacy features supported in other clients. Ensure your instance is running
> L141: WeaviateClient wcd = WeaviateClient.connectToWeaviateCloud("my-cluster-url.io", "my-api-key");

## 星数曲线

```mermaid
xychart-beta
    title "weaviate/java-client 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-13 34 → 2026-12-12 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8162121c1a74` · [字段定义](../../DATASET.md)*
