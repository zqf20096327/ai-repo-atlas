# qdrant/migration

⭐ 86 · Go · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/qdrant/migration) · 组织维护

**Qdrant 官方数据迁移 CLI：从 17 类来源迁向量数据**

Qdrant 提供的命令行迁移工具，将 Chroma、Pinecone、Milvus、Weaviate、Redis、MongoDB、OpenSearch/Elasticsearch、pgvector、FAISS 等来源的数据迁移到 Qdrant，支持中断后断点续传。以容器镜像和独立二进制两种形式分发，二进制不支持 FAISS（仅容器镜像可用）。README 按来源给出示例命令与参数表，部分来源（Weaviate/Redis/MongoDB）需先手动创建维度匹配的 Qdrant 集合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 17 类迁移来源，包括另一个 Qdrant 实例
- 中断后可断点续传（resumable transfers）
- 容器镜像与独立二进制两种分发形式
- 按来源提供 CLI 参数表与示例命令

## 适用场景

- 把 Chroma/Pinecone 等向量库的数据迁到 Qdrant
- 将 Postgres pgvector、Elasticsearch 中的向量数据迁移
- 在 Qdrant 实例之间复制数据
- 从 S3 Vectors、DynamoDB 导入向量数据

## 场景标签

 · 领域:数据库/向量检索基础设施

## 证据(README 行号)

> L3: CLI tool for migrating data to Qdrant with support for resumable transfers in case of interruptions.
> L29: The tool is distributed as a container image and as a standalone binary. The binary supports every source except FA

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/migration 星数(近 5 点)"
    x-axis ["2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-12-03"]
    y-axis "stars" 84 --> 87
    line [85, 86, 85, 86, 86]
```

2026-10-31 85 → 2026-12-03 86（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `d68363ae21b1` · [字段定义](../../DATASET.md)*
