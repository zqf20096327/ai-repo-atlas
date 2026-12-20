# pinecone-io/go-pinecone

⭐ 68 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/pinecone-io/go-pinecone) · [官网](https://pkg.go.dev/github.com/pinecone-io/go-pinecone/v5/pinecone) · 组织维护

**Pinecone 向量数据库的 Go 官方客户端 SDK**

Pinecone 数据库的官方 Go 客户端，面向使用 Pinecone 云端向量数据库服务的开发者。通过 gRPC 支持向量索引的写入、查询、更新、删除与列举，覆盖控制平面与数据平面 API；提供文档 API（全文检索+向量检索）、托管模型的集成嵌入、Inference API（生成嵌入与重排序）及 Admin API（项目、API key、用户管理）。要求 Go 1.26+ 与 Pinecone API key，目标 API 版本 2026-10；不再支持创建基于 pod 的索引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Vectors API 经 gRPC 对向量索引执行 upsert/query/fetch/update/delete/list
- Inference API 调用 Pinecone 托管模型生成嵌入与重排序
- 文档 API 支持全文检索、查询字符串与向量检索
- Admin API 管理项目、组织、API key 与用户

## 适用场景

- 在 Go 服务中读写 Pinecone 向量索引实现语义检索
- 用托管嵌入模型简化文档入库与查询流程
- 通过 Admin API 管理组织的 API key 与用户权限

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: The Pinecone Go SDK is the official Go client for Pinecone Database.
> L10: - **Vectors API**: Upsert, query, fetch, update, delete, and list records in vector indexes over gRPC.
> L13: - **Inference API**: Generate embeddings and rerank results with models hosted by Pinecone.

## 星数曲线

```mermaid
xychart-beta
    title "pinecone-io/go-pinecone 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-12-04", "2026-12-13", "2026-12-18", "2026-12-20"]
    y-axis "stars" 67 --> 71
    line [68, 70, 69, 68, 68]
```

2026-11-21 68 → 2026-12-20 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7537ef7ce7a9` · [字段定义](../../DATASET.md)*
