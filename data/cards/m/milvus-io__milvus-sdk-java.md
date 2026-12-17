# milvus-io/milvus-sdk-java

⭐ 501 · Java · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/milvus-io/milvus-sdk-java) · [官网](https://milvus.io) · 组织维护

**Java 开发者接入 Milvus 向量数据库的官方 SDK**

Milvus 向量数据库的 Java SDK，通过 Maven Central 发布。README 给出 Milvus 服务端与 SDK 各版本的兼容对照表（2.0 至 3.0.x），提供 Maven/Gradle 依赖配置，并从 v2.5.2 起拆分为核心 SDK 与 BulkWriter 两个包；另提供 Spring Boot starter（Java 17+）自动配置 MilvusClientV2，以及可选的 gRPC zstd 压缩开关。要求 Java 8 以上与 Maven 或 Gradle，日志依赖 SLF4J 需加入 classpath。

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

- 覆盖 Milvus 2.0–3.0.x 的版本兼容对照表
- 提供 Maven/Gradle 三种语法（Groovy/Kotlin）的依赖配置
- Spring Boot starter 按 milvus.* 属性自动配置 MilvusClientV2
- v2.5.2 起拆分出独立的 milvus-sdk-java-bulkwriter 包

## 适用场景

- 在 Java 应用中连接和操作 Milvus 向量数据库
- Spring Boot 项目通过 starter 快速集成 Milvus 客户端
- 需要批量导入数据时使用 BulkWriter 包

## 场景标签

 · 领域:数据库/向量检索基础设施

## 证据(README 行号)

> L1: # Milvus Java SDK
> L5: Java SDK for Milvus. To contribute to this project, please read our contribution guidelines first.
> L14: The following table shows compatibilities between Milvus and Java SDK.

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/milvus-sdk-java 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-12-16", "2026-12-17"]
    y-axis "stars" 499 --> 502
    line [501, 500, 501, 501]
```

2026-11-18 501 → 2026-12-17 501（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `b5151f04fb58` · [字段定义](../../DATASET.md)*
