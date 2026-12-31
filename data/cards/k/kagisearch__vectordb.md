# kagisearch/vectordb

⭐ 807 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kagisearch/vectordb) · [官网](https://vectordb.com) · 组织维护

**给开发者用的本地轻量文本嵌入检索库**

面向 Python 开发者的本地向量检索库：将文本分块、嵌入与向量搜索封装在一个包内，无需运行独立服务器。支持按元数据过滤、更新/删除已存文本、返回匹配片段周边上下文，持久化到单个文件且失败保存保留旧内容。嵌入模型可选内置三档、任意 HuggingFace Sentence Transformers 模型或自定义 BaseEmbedder 实现；向量检索默认使用 Faiss，安装可选的 mrpt 后在 3000+ 片段场景自动启用。PyPI 包名为 vectordb2，导入名为 vectordb。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分块、嵌入、向量搜索合一，无需运行服务器
- 支持元数据过滤、按元数据检索、更新与删除
- 可选内置/HuggingFace/自定义嵌入模型
- 持久化为单文件，检索默认用 Faiss，可选 mrpt

## 适用场景

- 按兴趣过滤 RSS 订阅内容
- 为本地笔记建立语义检索
- 给应用加轻量级文本相似度查询

## 场景标签

`语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: VectorDB is a simple, lightweight, fully local, end-to-end solution for using embeddings-based text retrieval.
> L11: - Text chunking, embeddings and vector search in one small package, with no server to run

## 星数曲线

```mermaid
xychart-beta
    title "kagisearch/vectordb 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 806 --> 808
    line [807, 807]
```

2026-12-30 807 → 2026-12-31 807（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0d6a372aa6ec` · [字段定义](../../DATASET.md)*
