# StreamIntelligenceLab/Kolibrie

⭐ 67 · Rust · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/StreamIntelligenceLab/Kolibrie) · [官网](https://streamintelligencelab.github.io/Kolibrie-website/) · 组织维护

**Rust 实现的 SPARQL 引擎与 RDF 流处理工具，供图数据处理者使用**

以 Rust 编写的 SPARQL 查询引擎与 RDF 流处理引擎：支持 RDF/XML、Turtle、N3、N-Triples 解析，SPARQL SELECT/Update 查询、FILTER、聚合、嵌套查询与流式滑动窗口；内置 Volcano 成本优化器、字典编码与基于规则的知识图谱推理（前向/后向链）。由 KU Leuven Stream Intelligence Lab 开发，面向 IoT 与边缘场景的流推理研究。提供 Rust API、Python 绑定与 Web UI，需 Rust 1.85+，ML 功能依赖 uv 与 Python 3.10+。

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

- 支持 SPARQL 1.2 RL 规则集执行与 W3C 测试套件
- Rayon/Crossbeam 并行处理与 SIMD 加速查询过滤聚合
- 通过 PyO3 绑定在引擎内运行 Python ML 模型（ml feature）
- 提供 Docker Compose 的 Web UI 与开发环境两种部署 profile

## 适用场景

- 对大规模 RDF 数据集执行 SPARQL 查询与聚合分析
- 构建知识图谱并做基于规则的动态推理
- 处理带时间戳三元组的流数据与滑动窗口分析
- 在 Python ML 工作流中调用 RDF 查询与推理能力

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
    x-axis ["2026-11-06", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-12-06"]
    y-axis "stars" 61 --> 68
    line [62, 63, 64, 65, 66, 67, 67]
```

2026-11-06 62 → 2026-12-06 67（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `52fc1e962ac2` · [字段定义](../../DATASET.md)*
