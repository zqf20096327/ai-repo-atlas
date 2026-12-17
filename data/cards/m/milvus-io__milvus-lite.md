# milvus-io/milvus-lite

⭐ 470 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/milvus-io/milvus-lite) · 组织维护

**本地运行的轻量 Milvus 向量数据库，用于开发测试**

Milvus 的轻量纯 Python 实现，面向本地开发、notebook、测试和小规模 AI 应用：通过本地 .db 文件或嵌入式 gRPC 服务器暴露 pymilvus API，代码可迁移到 Milvus Standalone/Distributed 或 Zilliz Cloud。存储采用 LSM 风格引擎（WAL、内存表、Parquet 段、FAISS 索引），支持稠密/稀疏向量检索、BM25 全文与混合检索、标量与几何过滤。定位为原型与本地负载；单进程写限制、无认证/RBAC/TLS，不支持生产分布式部署。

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

- 纯 Python 实现，pip 安装后以 MilvusClient("./demo.db") 直接使用
- 稠密向量检索、精确稀疏内积检索、BM25 全文检索与混合检索（WeightedRanker/RRFRanker）
- 可运行嵌入式 gRPC 服务器支持多客户端开发
- 导出工具可将集合导出为 Milvus BulkWriter JSON 供迁移使用

## 适用场景

- 本地原型化 RAG 应用的向量存储与检索
- 单元测试中嵌入使用向量数据库而无需部署服务
- 将本地数据导出后迁移到 Milvus 集群或 Zilliz Cloud

## 场景标签

`向量数据库` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L9: Milvus Lite is a lightweight version of Milvus for local development, notebooks, tests, and small-scale AI applicati
> L11: This generation of Milvus Lite is rebuilt from scratch in pure Python. Instead of wrapping the full C++ Milvus core

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/milvus-lite 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 465 --> 471
    line [466, 467, 468, 469, 470, 470]
```

2026-11-18 466 → 2026-12-17 470（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0d31e86fed08` · [字段定义](../../DATASET.md)*
