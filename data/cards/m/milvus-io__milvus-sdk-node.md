# milvus-io/milvus-sdk-node

⭐ 198 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/milvus-io/milvus-sdk-node) · [官网](https://milvus-io.github.io/milvus-sdk-node/) · 组织维护

**给 Node.js 开发者提供 Milvus 向量数据库的官方 SDK 客户端**

Milvus 向量数据库的官方 Node.js SDK（npm 包 @zilliz/milvus2-sdk-node），提供 gRPC 与 HTTP 两类客户端。API 覆盖向量相似搜索、标量过滤、混合多向量检索与重排、集合/索引/分区/数据库/RBAC 用户与角色/别名/资源组管理，以及批量导入、flush/压实、健康检查等系统操作。支持 5 种向量类型与多种距离度量（L2/IP/余弦/Hamming/Jaccard/BM25），按 Milvus 服务端版本区分 SDK 大版本，要求 Node.js v18+。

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

- 提供 gRPC（MilvusClient）与 HTTP（HttpClient，REST v2）双客户端
- 覆盖向量/标量搜索、聚合查询、异步迭代器分页与多向量混合检索（RRF 重排）
- 完整管理 API：集合、索引、分区、数据库、RBAC、别名、资源组
- 支持 Float/Binary/Float16/BFloat16/Int8/Sparse 六类向量与版本条件升级

## 适用场景

- 在 Node.js/TypeScript 服务中接入 Milvus 做向量相似搜索
- 为 RAG 应用管理向量集合、索引与数据写入
- 通过 HTTP-only 环境调用 Milvus REST v2 接口
- 做多租户分区键路由与批量数据导入

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: Official Node.js SDK for Milvus vector database. Provides gRPC and HTTP clients for vector similarity search, metada
> L5: **Package**: `@zilliz/milvus2-sdk-node` | **Node.js**: v18+ | **License**: Apache-2.0

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/milvus-sdk-node 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 196 --> 200
    line [199, 198, 199, 198, 197, 198, 198]
```

2026-11-26 199 → 2026-12-25 198（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b78fcf235f3e` · [字段定义](../../DATASET.md)*
