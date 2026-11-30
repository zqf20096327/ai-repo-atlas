# milvus-io/milvus-sdk-java

⭐ 500 · Java · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/milvus-io/milvus-sdk-java) · [官网](https://milvus.io) · 组织维护

**Milvus 向量数据库的 Java 客户端 SDK**

为 Java 应用提供连接与操作 Milvus 向量数据库的 SDK，提供 MilvusClientV2 客户端与连接配置。通过 Maven Central 分发，兼容 Milvus 2.0 至 3.0.x 各版本。自 v2.5.2 起拆分为 milvus-sdk-java 与 milvus-sdk-java-bulkwriter 两个包，BulkWriter 因依赖较多可按需引入。另提供 Spring Boot starter（Java 17+）自动配置客户端，支持可选的 zstd gRPC 压缩。要求 Java 8 或更高，依赖 SLF4J 记录日志。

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

- 提供 MilvusClientV2 客户端与 ConnectConfig 连接配置
- v2.5.2 起拆分出独立的 BulkWriter 包
- 提供 Spring Boot starter 自动配置 MilvusClientV2
- 支持可选 zstd gRPC 压缩（需服务端支持）

## 适用场景

- 在 Java 项目中通过 Maven/Gradle 接入 Milvus
- Spring Boot 应用自动装配 Milvus 客户端
- 批量导入数据时按需引入 BulkWriter 包

## 场景标签

 · 领域:数据库/向量检索基础设施

## 证据(README 行号)

> L5: Java SDK for Milvus. To contribute to this project, please read our contribution guidelines first.
> L79: For Spring Boot applications (Java 17+), the `milvus-sdk-java-spring-boot-starter` package auto-configures a `Milvu

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/milvus-sdk-java 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-30"]
    y-axis "stars" 498 --> 502
    line [499, 500, 499, 500, 501, 500, 500]
```

2026-10-28 499 → 2026-11-30 500（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `82b94e2f3758` · [字段定义](../../DATASET.md)*
