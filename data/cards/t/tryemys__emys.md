# tryemys/emys

⭐ 29 · Go · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/tryemys/emys) · 个人维护

**给 Go 开发者的可嵌入全文+语义搜索引擎库**

Go 1.25+ 的进程内（in-process）嵌入式搜索引擎库，包含两个可独立使用或共享文档 ID 的引擎：全文检索（词法搜索）支持词、短语、前缀、字段与布尔查询语法，内置三种倒排索引和 BM25/TFIDF 评分；语义搜索支持文档分块、嵌入编码与 HNSW 向量索引的余弦检索，可用 llama.cpp 适配器接入本地嵌入模型，也可直接传入预计算向量。提供快照/段/流三种持久化格式、批量索引提交语义与候选过滤；文件锁支持 Linux/macOS/FreeBSD/Android/iOS，Windows 不支持锁。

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

- 全文与语义双引擎，可独立使用或共享文档 ID
- 三种内置倒排索引与 BM25/TFIDF 评分、rank profile 权重配置
- HNSW 向量索引与 Float32/Int8 内存量化选项
- 快照、sealed segment、stream bundle 三种持久化格式

## 适用场景

- 在 Go 应用内嵌全文检索，无需外部服务
- 对文档做语义检索并回显命中的原文片段
- 用本地嵌入模型（llama.cpp）建立本地向量索引
- 为术语/日志 ID 等场景建立持久化倒排索引

## 场景标签

`语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: Full-text and semantic search for Go 1.25+. Use either engine independently
> L10: |Search documents by meaning|Semantic search|
> L80: Use the optional llama.cpp adapter or wrap

## 星数曲线

```mermaid
xychart-beta
    title "tryemys/emys 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-24 29 → 2026-12-25 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2b6eed49bb98` · [字段定义](../../DATASET.md)*
