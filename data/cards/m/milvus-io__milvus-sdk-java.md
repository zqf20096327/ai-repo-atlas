# milvus-io/milvus-sdk-java

⭐ 500 · Java · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/milvus-io/milvus-sdk-java) · [官网](https://milvus.io) · 组织维护

**Milvus 向量数据库的 Java 客户端 SDK**

面向 Java 开发者提供连接与操作 Milvus 向量数据库的客户端 SDK，通过 Maven 或 Gradle 引入依赖即可使用，要求 Java 8 及以上。README 给出 SDK 与 Milvus 各版本（2.0 至 3.0.x）的兼容对照表；自 v2.5.2 起拆分为 milvus-sdk-java 与 milvus-sdk-java-bulkwriter 两个包；另提供 Spring Boot Starter 自动配置 MilvusClientV2，可选启用 zstd gRPC 压缩。SLF4J 为日志所需依赖，examples 目录提供示例代码。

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

- Maven Central 发布，Maven/Gradle 三种方式引入依赖
- SDK 与 Milvus 2.0–3.0.x 版本兼容对照表
- v2.5.2 起拆分出独立 bulkwriter 包
- Spring Boot Starter 从 milvus.* 属性自动配置客户端

## 适用场景

- 在 Java 应用中读写 Milvus 向量数据库
- Spring Boot 项目集成 Milvus 客户端
- 批量导入数据到 Milvus（BulkWriter）

## 场景标签

 · 领域:数据库/基础设施

## 证据(README 行号)

> L1: # Milvus Java SDK
> L5: Java SDK for Milvus. To contribute to this project, please read our contribution guidelines first.
> L79: For Spring Boot applications (Java 17+), the `milvus-sdk-java-spring-boot-starter` package auto-configures a `Milvu

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/milvus-sdk-java 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-12-05"]
    y-axis "stars" 498 --> 502
    line [500, 499, 500, 501, 500, 500]
```

2026-11-02 500 → 2026-12-05 500（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `4695fd548ca4` · [字段定义](../../DATASET.md)*
