# weaviate/java-client

⭐ 34 · Java · BSD-3-Clause · 推送 2026-12-18 · [GitHub](https://github.com/weaviate/java-client) · 组织维护

**Weaviate 向量数据库的官方 Java 客户端**

Weaviate 官方发布的 Java 客户端（client6），供 Java 开发者通过 Maven/Gradle 依赖接入 Weaviate 实例。提供连接管理（本地/Weaviate Cloud/API Key/OAuth 等认证）、集合（collection）管理、数据插入与批量写入、向量嵌入（1 维与多维 Vectors 抽象）以及 nearVector/BM25/hybrid 等查询 API；API 面大量采用 Tucked Builder 模式以支持静态类型与自动补全。要求服务端至少 v1.32，Java 9+ 需添加 JVM --add-opens 参数，不支持旧版客户端的诸多遗留特性。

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

- 官方 Maven 依赖（io.weaviate:client6）与 Uber JAR shaded 版本
- 支持 API Key、资源所有者密码、客户端凭证、bearer token 等认证方式
- Vectors 抽象支持 1 维与多维（ColBERT 类）向量嵌入
- 集合管理与数据/查询命名空间，CollectionHandle 线程安全

## 适用场景

- 在 Java 应用中连接并操作 Weaviate 向量数据库
- 向集合写入带向量嵌入的数据并执行语义/hybrid 检索
- 通过 Weaviate Cloud 接入托管集群

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L5: Official Weaviate Java Client.
> L8: > `client6` does not support many of the legacy features supported in other clients. Ensure your instance is running
> L125: ### Connecting to a Weaviate instance

## 星数曲线

```mermaid
xychart-beta
    title "weaviate/java-client 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-27 34 → 2026-12-26 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `437e149de702` · [字段定义](../../DATASET.md)*
