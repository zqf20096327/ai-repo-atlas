# pinecone-io/python-sdk

⭐ 457 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/pinecone-io/python-sdk) · [官网](https://pinecone-io.github.io/python-sdk/) · 组织维护

**为 Python 开发者提供 Pinecone 向量数据库的官方客户端**

Pinecone 官方 Python SDK，提供客户端从 Python 创建和管理索引、upsert 与查询记录、运行推理操作。支持 schema 声明的文档索引与遗留的 upsert/query 接口，提供基于 asyncio 的异步客户端与上下文管理器。要求 Python 3.10+，通过 pip 安装，使用 API key 认证，配置支持超时设置与 DEBUG 日志。开发端使用 uv 管理依赖、运行测试/类型检查/lint。Apache-2.0 许可。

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

- 提供同步与 asyncio 异步两套客户端
- 支持 schema 声明的文档索引（index.documents 读写）
- 支持内置嵌入的集成索引与推理操作
- upsert 异步应用，写入后不保证立即可查

## 适用场景

- 在 Python 应用中接入 Pinecone 向量数据库做检索
- 构建 RAG 应用中的向量存储与查询环节
- 从 Python 管理索引的创建与配置

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: The Pinecone Python SDK provides a client for the Pinecone vector database. Use it to create and manage indexes, ups
> L16: pip install pinecone

## 星数曲线

```mermaid
xychart-beta
    title "pinecone-io/python-sdk 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-19", "2026-12-26", "2026-12-27"]
    y-axis "stars" 455 --> 459
    line [456, 457, 458, 457, 457]
```

2026-11-28 456 → 2026-12-27 457（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8a9c6efd7303` · [字段定义](../../DATASET.md)*
