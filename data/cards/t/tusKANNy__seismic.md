# tusKANNy/seismic

⭐ 144 · Rust · MIT · 推送 2026-12-02 · [GitHub](https://github.com/tusKANNy/seismic) · 组织维护

**面向学习型稀疏向量的微秒级检索引擎（Rust+Python）**

以 Rust 编写并提供 Python 绑定的稀疏向量检索引擎：读取 jsonl 格式的稀疏向量集合（token→分数），建立倒排索引并以近似算法检索，提供标准、压缩（DotPacking8）与大词表（>65K token）三种索引变体，支持多线程批量查询与加载文档原文的 RAG 检索模式。通过 pip 安装，或从源码编译以启用硬件特定优化。采用 MIT 许可并附加引用许可：使用该软件产出材料时须引用其论文。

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

- 三种索引变体：标准、DotPacking8 压缩、大词表 SeismicIndexLV
- RAG 模式：load_content=True 检索时返回文档原文
- 多线程 batch_search 批量查询
- Python API（pyseismic-lsr）与 Rust API（cargo add seismic）双接口

## 适用场景

- 为 SPLADE 类学习型稀疏表示构建检索索引
- 在 RAG 流水线中做稀疏向量检索并返回文档内容
- 大规模稀疏向量集合的内存压缩与快速查询

## 场景标签

`RAG` `向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: Seismic is a fast and lightweight search engine for learned sparse embeddings, written in Rust with Python bindings.
> L35: and then exploit Seismic to retrieve your set of queries quickly
> L48: - **Multiple index variants** — Standard (`SeismicIndex`), compressed (`SeismicIndexDotPacking8`), and large vocabu

## 星数曲线

```mermaid
xychart-beta
    title "tusKANNy/seismic 星数(近 7 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-20", "2026-12-03", "2026-12-04"]
    y-axis "stars" 138 --> 145
    line [140, 139, 141, 142, 143, 144, 144]
```

2026-11-01 140 → 2026-12-04 144（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2e96afa67312` · [字段定义](../../DATASET.md)*
