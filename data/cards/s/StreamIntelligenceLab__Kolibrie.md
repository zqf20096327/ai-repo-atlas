# StreamIntelligenceLab/Kolibrie

⭐ 67 · Rust · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/StreamIntelligenceLab/Kolibrie) · [官网](https://streamintelligencelab.github.io/Kolibrie-website/) · 组织维护

**面向开发者/研究者的 Rust SPARQL 引擎与 RDF 流处理工具包**

Rust 实现的 SPARQL 查询引擎与 RDF 流处理（RSP）工具包，提供 RDF/XML、Turtle、N3、N-Triples 解析，SPARQL SELECT/Update 查询、查询构建器 API、Volcano 代价优化器、滑动窗口流操作，以及带 ABox/TBox 断言、规则推理与 backward chaining 的知识图谱推理器。通过 PyO3 与 Python ML 框架集成，提供 Python 绑定与 Web UI（HTTP 服务器）。由 KU Leuven Stream Intelligence Lab 开发，面向语义数据处理与流推理研究场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SPARQL 查询与六种 Update 形式，Volcano 代价优化器选执行计划
- 知识图谱推理：ABox/TBox 断言、动态规则推理、backward chaining
- RDF 流处理：时间戳三元组与滑动窗口操作
- PyO3 Python 绑定与 ml feature 运行 Python 模型

## 适用场景

- 解析、存储并查询大规模 RDF 数据集
- 对带时间戳的三元组流做滑动窗口分析
- 构建知识图谱并做基于规则的推理
- 从 Python 调用查询 API 与推理功能

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L9: **Kolibrie** is a high-performance, concurrent, and feature-rich SPARQL query engine implemented in Rust. Designed f
> L15: **Kolibrie** is developed within the Stream Intelligence Lab at KU Leuven, under the supervision of Prof. Pieter Bo
> L26: - **Reasoner**: Provides robust support for building and querying knowledge graphs, including ABox (instance-level)

## 星数曲线

```mermaid
xychart-beta
    title "StreamIntelligenceLab/Kolibrie 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-12-06"]
    y-axis "stars" 61 --> 68
    line [62, 63, 64, 65, 66, 67, 67]
```

2026-11-06 62 → 2026-12-06 67（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d0fcc14114c7` · [字段定义](../../DATASET.md)*
