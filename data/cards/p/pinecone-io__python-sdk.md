# pinecone-io/python-sdk

⭐ 458 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/pinecone-io/python-sdk) · [官网](https://pinecone-io.github.io/python-sdk/) · 组织维护

**Pinecone 向量数据库的官方 Python 客户端 SDK**

为 Pinecone 向量数据库提供 Python 客户端：创建与管理索引、写入与查询记录、运行推理操作。提供同步与 asyncio 异步客户端两种用法；新版以 schema 声明文档索引并通过 index.documents 读写，旧版索引分别使用 upsert/query 或 upsert_records/search 接口；写入为异步生效，检索结果可能非即时可见。要求 Python 3.10+，通过 API key 连接云服务。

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

- 同步与 asyncio 异步客户端
- 文档索引 schema 声明与 documents 读写接口
- 内置嵌入的集成索引支持
- uv 管理的开发依赖与单元/集成测试流程

## 适用场景

- 在 Python 应用中接入 Pinecone 向量检索
- 构建 RAG 应用的向量索引与查询
- 通过 asyncio 在异步服务中调用 Pinecone

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: The Pinecone Python SDK provides a client for the Pinecone vector database. Use it to create and manage indexes, ups
> L5: Requires Python 3.10+.

## 星数曲线

```mermaid
xychart-beta
    title "pinecone-io/python-sdk 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-02", "2026-12-19"]
    y-axis "stars" 455 --> 459
    line [457, 456, 457, 458]
```

2026-11-20 457 → 2026-12-19 458（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `989114fff577` · [字段定义](../../DATASET.md)*
