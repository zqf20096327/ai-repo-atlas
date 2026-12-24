# milvus-io/milvus-lite

⭐ 471 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/milvus-io/milvus-lite) · 组织维护

**Milvus 的轻量本地版：本地开发与测试用向量数据库**

Milvus 的轻量版本，面向本地开发、notebook、测试和小规模 AI 应用。通过本地 .db 文件或内嵌 gRPC 服务器暴露 pymilvus API，代码可迁移至 Milvus Standalone、Distributed 或 Zilliz Cloud。纯 Python 实现，采用 LSM 风格存储引擎（WAL、内存 memtable、Parquet 段、段级 FAISS 索引）。定位为原型与本地工作负载，不支持生产级分布式部署、认证/RBAC/TLS，写入需串行化，旧版 v1 .db 文件不兼容需重新导入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 .db 文件即用（MilvusClient("./demo.db")）或独立 gRPC 服务器模式
- 稠密向量检索、稀疏精确检索、BM25 全文检索与混合检索（WeightedRanker/RRFRanker）
- Milvus 风格标量/几何过滤、动态字段、分区、别名、快照等特性
- dump 命令导出为 BulkWriter JSON，可对接 Milvus Bulk Insert 或 Zilliz Cloud 导入

## 适用场景

- 本地原型开发与小规模 AI 应用中的向量检索
- notebook 与测试环境中用 pymilvus API 做数据管理
- 将数据导出迁移到 Milvus 集群或 Zilliz Cloud

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L9: Milvus Lite is a lightweight version of Milvus for local development, notebooks, tests, and small-scale AI applicati
> L13: Milvus Lite is intended for prototyping and local workloads. For large-scale production deployments, use Milvus Sta
> L24: - Standalone local gRPC server for multi-client development.

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/milvus-lite 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-23", "2026-12-24"]
    y-axis "stars" 465 --> 472
    line [466, 467, 468, 469, 470, 471, 471]
```

2026-11-25 466 → 2026-12-24 471（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6b9e84b8c900` · [字段定义](../../DATASET.md)*
