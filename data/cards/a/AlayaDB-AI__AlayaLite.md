# AlayaDB-AI/AlayaLite

⭐ 210 · C++ · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/AlayaDB-AI/AlayaLite) · [官网](http://www.alayadb.tech/) · 组织维护

**轻量级 Python 向量数据库：提供内存图索引与磁盘量化图索引**

以 Python SDK 形式提供的向量数据库：包含两条索引路径——内存中的 graph+RaBitQ 路径用于低延迟检索，以及面向超出内存规模的亿级数据的 LASER 磁盘量化图索引。支持多线程扩展（基于 C++20 协程优化）、量化方法/度量/数据类型自定义，Collection 支持带元数据过滤的混合检索。通过 pip/uv 安装；LASER 在 Linux x86_64、macOS、Windows x64 平台提供，Linux 需 libaio 头文件，LASER extras 依赖 scikit-learn/faiss-cpu/tqdm。采用 AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一包内两条索引路径：内存 graph+RaBitQ 与磁盘 LASER 量化图索引
- Collection 支持带文档 ID、文档与元数据过滤的混合检索
- 基于 C++20 协程的多线程扩展
- 附带 ANN-Benchmarks 与 VectorDBBench 复现说明

## 适用场景

- 为 RAG 应用存储和检索向量并按元数据过滤文档
- 数据集超出内存时用 LASER 磁盘索引做大规模检索
- 在本地复现其 ANN-Benchmarks/VectorDBBench 基准结果

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3:  AlayaLite – A Fast, Flexible Vector Database for Everyone .
> L19: - **Two index paths in one package**: an in-memory graph + RaBitQ path for low-latency
> L51: Use `Collection` when you want ANN results together with document IDs,

## 星数曲线

```mermaid
xychart-beta
    title "AlayaDB-AI/AlayaLite 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-20", "2026-12-05"]
    y-axis "stars" 209 --> 212
    line [211, 210, 211, 210, 210]
```

2026-11-02 211 → 2026-12-05 210（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `31f8401d7967` · [字段定义](../../DATASET.md)*
