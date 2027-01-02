# tryemys/emys

⭐ 32 · Go · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/tryemys/emys) · 个人维护

**Go 进程内嵌入式搜索引擎：全文检索与语义搜索**

面向 Go 1.25+ 开发者的进程内搜索库，全文与语义两个引擎可独立使用或共享文档 ID。全文部分提供关键词、短语、前缀与字段查询，内置三种索引结构，支持 BM25/TFIDF 评分与语言处理管线；语义部分基于 HNSW 向量索引，文本向量化需外部 embedding 模型（如 llama-server），也可使用预计算向量。支持快照/段/流三种持久化格式与增量提交，存储依赖原子重命名与文件锁，Windows 平台不支持锁。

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

- 全文引擎支持精确、位置与前缀搜索及 BM25/TFIDF 评分
- 语义搜索使用 HNSW 向量索引，支持预计算向量输入
- 提供快照、只读段、流 bundle 三种持久化格式
- 批量索引支持进度回调与崩溃后恢复检查

## 适用场景

- 在 Go 应用中嵌入关键词/字段全文检索
- 对文档做语义搜索并按文档分组返回段落
- 本地或远程 embedding 服务配合构建向量检索

## 场景标签

`语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: Full-text and semantic search for Go 1.25+. Use either engine independently
> L5: encoding needs an embedding model; you can also supply precomputed vectors.
> L69: ## Semantic search

## 星数曲线

```mermaid
xychart-beta
    title "tryemys/emys 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 28 --> 33
    line [29, 32, 32]
```

2026-12-24 29 → 2027-01-02 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a8b41dd87beb` · [字段定义](../../DATASET.md)*
