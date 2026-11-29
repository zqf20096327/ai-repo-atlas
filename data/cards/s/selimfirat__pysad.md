# selimfirat/pysad

⭐ 322 · Python · BSD-3-Clause · 推送 2026-11-28 · [GitHub](https://github.com/selimfirat/pysad) · [官网](https://pysad.readthedocs.io/en/stable/) · 个人维护 · 中文 README

**面向 Python 流式异常检测的在线检测器算法库**

PySAD 提供 50+ 种多变量与单变量流式异常检测器（LODA、RRCF、Half-Space Trees、xStream、DAMP、SAND 等），每个数据点到达时即评分并增量学习，配合保形校准器、阈值过滤器输出告警，内置 10 种漂移监测器与 prequential 评估工具（AUROC/AUPR）。核心用纯 NumPy/SciPy 实现，无需 JVM；带 pysad-live CLI 与 MCP 服务器，可通过适配器接入 PyOD、River、scikit-learn、CapyMoa 生态。目标用户是处理实时数据流的开发者与科研人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 在线检测器覆盖统计、森林/草图、子序列、图等方法类别
- 保形/极值/高斯尾校准器将任意原始分数归一到 [0,1] 并触发告警
- 用 | 与 & 组合预处理、检测、校准的管道语法，LODA.explain_partial 提供特征归因
- 通过 PySADToRiverAdapter 等适配器接入 River、scikit-learn、CapyMoa、PyOD

## 适用场景

- 对传感器或指标数据流逐点做在线异常评分与告警
- 检测欺诈、入侵等带概念漂移的流式场景
- 在 17 个 ODDS 数据集与 58 条 NAB 序列上做 prequential 基准评估
- 把已有 PyOD 批量检测器包装为滑窗在线模型

## 场景标签

 · 领域:机器学习/异常检测

## 证据(README 行号)

> L7:  Streaming anomaly detection in Python for multivariate and univariate data streams.
> L53: Every detector learns from and scores one point at a time with `fit_partial`, `score_partial` and `fit_score_partia
> L57: Covers multivariate and univariate streams: robust/seasonal statistics (`MAD`, `SeasonalHybridESD`, `FluxEV`), fore

## 星数曲线

```mermaid
xychart-beta
    title "selimfirat/pysad 星数(近 11 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-29"]
    y-axis "stars" 313 --> 323
    line [314, 315, 314, 318, 319, 320, 321, 322, 321, 322, 322]
```

2026-10-27 314 → 2026-11-29 322（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4716dc2e52d0` · [字段定义](../../DATASET.md)*
