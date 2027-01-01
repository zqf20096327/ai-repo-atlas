# tryemys/emys

⭐ 32 · Go · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/tryemys/emys) · 组织维护

**Go 进程内嵌入搜索引擎：全文与语义检索**

面向 Go 1.25+ 的进程内搜索引擎库，提供两条可独立使用或共享文档 ID 的检索路径：词法检索支持关键词、短语、前缀与字段查询，内置 slicedradix/hamt/flat 三种索引，提供 BM25/TFIDF 评分；语义检索基于 HNSW 向量索引与分块编码管线，可用 embedding 客户端或预计算向量。支持快照、密封段与流式 bundle 三种持久化格式，批量索引采用显式提交模型。词法持久化保存时暂停写、搜索可继续；Windows 不支持文件锁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 词法（BM25/TFIDF）与语义（HNSW 向量）双引擎，可共享文档 ID
- 快照/密封段/流式 bundle 三种持久化格式，支持 mmap 只读段
- 批量索引分块编码管线，带进度统计与失败取消语义
- llama.cpp 适配器连接本地嵌入模型，其他提供方通过包装函数接入

## 适用场景

- 在 Go 应用内做关键词、短语、前缀与字段检索
- 按文档语义含义检索并返回原文片段位置
- 对 Wikipedia 级别语料做分片索引与基准测试

## 场景标签

`语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: Full-text and semantic search for Go 1.25+. Use either engine independently
> L10: |Search documents by meaning|Semantic search|
> L80: Use the optional llama.cpp adapter with a

## 星数曲线

```mermaid
xychart-beta
    title "tryemys/emys 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 28 --> 33
    line [29, 32, 32]
```

2026-12-24 29 → 2027-01-01 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `eb19ca685b8b` · [字段定义](../../DATASET.md)*
