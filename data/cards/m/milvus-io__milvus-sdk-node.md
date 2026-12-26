# milvus-io/milvus-sdk-node

⭐ 198 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/milvus-io/milvus-sdk-node) · [官网](https://milvus-io.github.io/milvus-sdk-node/) · 组织维护

**Milvus 向量数据库的 Node.js 官方 SDK 客户端**

Milvus 向量数据库的官方 Node.js SDK，提供 gRPC 与 HTTP 两类客户端，覆盖向量相似搜索、标量过滤、集合/索引/分区/数据库/用户 RBAC/别名/资源组管理等完整操作，并支持混合搜索、稀疏向量（BM25）、批量导入、flush 与压缩等能力。面向在 Node.js 环境中操作 Milvus 的开发者；安装后需连接运行中的 Milvus 服务端（3.0.7+ 才能启用条件 upsert 等），本包本身不包含数据库。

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

- gRPC 与 HTTP 双客户端，覆盖集合/索引/分区/数据库/RBAC 全套管理 API
- 向量相似搜索、标量过滤查询、多向量混合搜索（RRF 重排）
- 支持 Float/Binary/Float16/BFloat16/Int8/稀疏六种向量类型与 BM25 度量
- searchIterator/queryIterator 异步分页遍历与 BulkWriter 离线导入文件生成

## 适用场景

- 在 Node.js 服务中接入 Milvus 做向量相似搜索
- 用脚本管理 Milvus 的集合、索引、分区与用户权限
- 构建 RAG 应用的向量检索层
- 批量导入向量数据到 Milvus

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: Official Node.js SDK for Milvus vector database. Provides gRPC and HTTP clients for vector similarity search, metada
> L5: **Package**: `@zilliz/milvus2-sdk-node` | **Node.js**: v18+ | **License**: Apache-2.0

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/milvus-sdk-node 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-26"]
    y-axis "stars" 196 --> 200
    line [199, 198, 199, 198, 197, 198, 198]
```

2026-11-27 199 → 2026-12-26 198（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b2a4d7b107b0` · [字段定义](../../DATASET.md)*
