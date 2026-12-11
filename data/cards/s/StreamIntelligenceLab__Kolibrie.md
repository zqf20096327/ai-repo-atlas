# StreamIntelligenceLab/Kolibrie

⭐ 67 · Rust · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/StreamIntelligenceLab/Kolibrie) · [官网](https://streamintelligencelab.github.io/Kolibrie-website/) · 组织维护

**Rust 实现的 SPARQL 查询引擎与 RDF 流处理库**

以 Rust 库形式提供的 SPARQL 查询引擎、RDF 流处理引擎与 RDF 工具包，支持 RDF/XML、Turtle、N3、TriG、N-Quads 等格式的解析与存储，提供 SELECT/UPDATE/FILTER/聚合等 SPARQL 查询，内置 Volcano 代价优化器、基于规则的知识图谱推理与滑动窗口流处理。通过 PyO3 提供 Python 绑定，ml 特性可在引擎内运行 Python 机器学习模型，支持神经符号流推理。由 KU Leuven Stream Intelligence Lab 开发，提供 WebUI 与 Docker 部署。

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

- 支持 RDF/XML、Turtle、N3、TriG、N-Quads 多格式解析与 SPARQL 查询/更新
- 内置 Volcano 代价优化器与规则推理（ABox/TBox 断言、向后链接）
- 支持时间戳三元组与滑动窗口的 RDF 流处理
- PyO3 绑定接入 Python ML 框架，ml 特性可在引擎内运行 Python 模型

## 适用场景

- 需要解析、存储和查询大规模 RDF 数据的应用
- 对 IoT/边缘时间戳数据流做滑动窗口分析
- 基于规则的知识图谱构建与推理
- 在 Rust 数据管道中嵌入 Python 机器学习模型

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L9: **Kolibrie** is a high-performance, concurrent, and feature-rich SPARQL query engine implemented in Rust. Designed f
> L15: **Kolibrie** is developed within the Stream Intelligence Lab at KU Leuven, under the supervision of Prof. Pieter Bo
> L29: - **Machine Learning Integration**: Seamlessly integrates with Python ML frameworks through PyO3 bindings.

## 星数曲线

```mermaid
xychart-beta
    title "StreamIntelligenceLab/Kolibrie 星数(近 7 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-12-11"]
    y-axis "stars" 61 --> 68
    line [62, 63, 64, 65, 66, 67, 67]
```

2026-11-12 62 → 2026-12-11 67（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `304fa9b5d387` · [字段定义](../../DATASET.md)*
