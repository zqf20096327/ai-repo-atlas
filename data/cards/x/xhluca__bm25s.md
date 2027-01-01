# xhluca/bm25s

⭐ 1,867 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/xhluca/bm25s) · [官网](https://bm25s.github.io) · 个人维护

**Python BM25 词法检索库：基于查询排序文档**

纯 Python 实现的 BM25 文本检索库，基于 Numpy 稀疏矩阵预计算全部 token 评分，0.2.0 起提供 numba JIT 后端加速；支持 ROBERTSON/ATIRE/BM25L/BM25+/Lucene 五种变体，默认 Lucene。提供 mmap 内存映射加载大索引、CSV/JSON/TXT/JSONL 文件的 CLI 索引与搜索、Hugging Face Hub 存取索引，并内置 MCP server 可将索引作为工具暴露给 LLM。核心依赖仅 Numpy，另可选 stemming 与 numba。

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

- 基于 Numpy 稀疏矩阵的预计算评分查询
- 支持 5 种 BM25 变体与 numba 加速后端
- 内置 CLI 与交互式索引选择器
- 内置 MCP server，可接入 Claude Desktop

## 适用场景

- 为 RAG 流程提供词法检索与召回
- 对本地 CSV/JSON 文档快速建索引并搜索
- 通过 MCP 在 LLM agent 中调用检索工具

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L21: Welcome to `bm25s`, a library that implements BM25 in Python, allowing you to rank documents based on a query. BM25
> L24: * **Fast**: `bm25s` is implemented in pure Python and leverage sparse matrices to store eagerly computed scores for
> L325: `bm25s` comes with a built-in Model Context Protocol (MCP) server, allowing you to expose your BM25 index as a too

## 星数曲线

```mermaid
xychart-beta
    title "xhluca/bm25s 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1828 --> 1870
    line [1831, 1832, 1834, 1836, 1838, 1844, 1850, 1853, 1856, 1857, 1858, 1861, 1862, 1863, 1864, 1867, 1867]
```

2026-12-02 1,831 → 2027-01-01 1,867（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `51e34980438c` · [字段定义](../../DATASET.md)*
