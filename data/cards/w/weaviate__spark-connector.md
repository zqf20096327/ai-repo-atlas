# weaviate/spark-connector

⭐ 35 · Scala · BSD-3-Clause · 推送 2026-12-14 · [GitHub](https://github.com/weaviate/spark-connector) · [官网](https://weaviate.io/developers/weaviate/tutorials/spark-connector) · 组织维护

**向 Weaviate 向量数据库写入 Spark 数据的连接器**

Apache Spark 与 Weaviate 向量数据库之间的官方连接器：在 Spark 作业中把 DataFrame 以批量或流式写入 Weaviate 集合，支持自带向量列、自定义文档 ID、apiKey/OIDC 认证、代理与 TLS 配置、多租户写入及一致性级别设置。通过 Maven Central、GitHub Release 下载 JAR、sbt 自建或 Databricks 集群库方式安装。仅支持 append 写入模式，不支持 upsert；1.5.0 起要求 Spark 4.3/Scala 2.13/Java 17。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Spark DataFrame 批量与流式写入 Weaviate
- 可传入已计算的向量列及命名向量/多向量
- 支持 apiKey、OIDC 多种认证与 TLS/代理配置
- 自动推断 Weaviate DataType 到 Spark DataType 的映射

## 适用场景

- 把 Spark 处理后的数据批量导入 Weaviate 向量数据库
- 流式写入持续同步数据到向量库
- 在 Databricks 集群中加载数据到 Weaviate

## 场景标签

 · 领域:数据工程/向量数据库

## 证据(README 行号)

> L2: For use in Spark jobs to populate a Weaviate vector database.
> L79: For authenticated clusters such as Weaviate Cloud the `apiKey` option can be used. All options, including OIDC, pro
> L142: Currently only the append write mode is supported. We do not yet support upsert or

## 星数曲线

```mermaid
xychart-beta
    title "weaviate/spark-connector 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-25"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-21 35 → 2026-12-25 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `7c4dd02013b1` · [字段定义](../../DATASET.md)*
