# StreamIntelligenceLab/Kolibrie

⭐ 67 · Rust · NOASSERTION · 推送 2026-11-26 · [GitHub](https://github.com/StreamIntelligenceLab/Kolibrie) · [官网](https://streamintelligencelab.github.io/Kolibrie-website/) · 组织维护

**Rust 实现的 SPARQL 数据库与 RDF 流处理引擎，支持神经符号流推理**

Kolibrie 是 KU Leuven Stream Intelligence Lab 开发的 Rust SPARQL 查询引擎与 RDF 工具集，提供 RDF/XML、Turtle、N3、N-Triples 解析，SPARQL SELECT/UPDATE 查询，Volcano 代价优化器，知识图谱构建与基于规则的推理（前向/后向链），以及带滑动窗口的 RDF 流处理。通过 PyO3 提供 Python 绑定并可嵌入 Python ML 模型。面向语义数据处理与流推理研究者，需 Rust 1.85+，可用 Docker 或源码构建运行，Web UI 跑在 8080 端口。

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

- 支持 RDF/XML、Turtle、N3、N-Triples 解析与 SPARQL SELECT/INSERT/DELETE 等 6 种 Update 形式
- 集成 Volcano 代价优化器与字典编码，支持 GRAPH、UNION、递归组模式
- 提供 ABox/TBox 断言、动态规则推理与后向链的知识图谱 Reasoner
- 支持时间戳三元组与滑动窗口的 RDF 流处理，并经 PyO3 绑定嵌入 Python ML 框架

## 适用场景

- 构建与查询知识图谱并做基于规则的推理
- 对带时间戳的三元组流做滑动窗口分析
- 在 Rust 项目中以库形式解析与查询 RDF 数据
- 通过 Python 绑定把 ML 模型嵌入查询流程

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L9: **Kolibrie** is a high-performance, concurrent, and feature-rich SPARQL query engine implemented in Rust. Designed f
> L15: **Kolibrie** is developed within the Stream Intelligence Lab at KU Leuven, under the supervision of Prof. Pieter Bo
> L28: - **Machine Learning Integration**: Seamlessly integrates with Python ML frameworks through PyO3 bindings.

## 星数曲线

```mermaid
xychart-beta
    title "StreamIntelligenceLab/Kolibrie 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 61 --> 68
    line [62, 63, 64, 65, 66, 67, 67]
```

2026-10-27 62 → 2026-11-29 67（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5298fdb84cce` · [字段定义](../../DATASET.md)*
