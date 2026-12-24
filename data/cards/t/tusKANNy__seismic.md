# tusKANNy/seismic

⭐ 146 · Rust · MIT · 推送 2026-12-08 · [GitHub](https://github.com/tusKANNy/seismic) · 组织维护

**面向学习型稀疏向量的检索引擎，供开发者索引与检索**

以 Rust 实现并提供 Python 绑定的稀疏向量检索引擎：对 JSONL 格式的稀疏向量集合建立倒排索引，支持微秒级近似检索与多线程批量查询。提供三种索引变体（标准、压缩 DotPacking8、大词表 SeismicIndexLV）、RAG 场景下随分数返回文档内容的模式。通过 pip 安装 pyseismic-lsr，或经 Rust 编译获取硬件级优化；采用 MIT 许可并附加引用许可条款。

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

- 三种索引变体：标准、DotPacking8 压缩、大词表（>65K token）
- RAG 模式：load_content=True 时随分数返回文档文本
- Python 与 Rust 双 API（pyseismic-lsr / cargo add seismic）
- batch_search 多线程批量查询

## 适用场景

- 为 SPLADE 类稀疏嵌入构建检索索引
- 在 RAG 管线中作为文档检索组件
- 对大规模稀疏向量集合做近似 kNN 检索

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: Seismic is a fast and lightweight search engine for learned sparse embeddings, written in Rust with Python bindings.
> L49: - **RAG-ready** — Build the index with `load_content=True` and retrieve document texts alongside scores (example)

## 星数曲线

```mermaid
xychart-beta
    title "tusKANNy/seismic 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-12", "2026-12-19", "2026-12-24"]
    y-axis "stars" 142 --> 147
    line [143, 144, 145, 146, 146]
```

2026-11-25 143 → 2026-12-24 146（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `88dbe4afef4c` · [字段定义](../../DATASET.md)*
