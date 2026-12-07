# selimfirat/pysad

⭐ 325 · Python · BSD-3-Clause · 推送 2026-12-06 · [GitHub](https://github.com/selimfirat/pysad) · [官网](https://pysad.readthedocs.io/en/stable/) · 个人维护

**流式异常检测库：逐点在线检测多变量/单变量异常**

Python 流式异常检测库，提供 50+ 在线检测器（LODA、RRCF、Half-Space Trees、xStream、DAMP、SAND 等），每个数据点到达时逐点打分与学习，内存有界。通过管道组合符将预处理、检测、校准串联，提供共形校准把任意分数映射到 [0,1] 并生成告警，含漂移监测与 prequential 评估（AUROC 等 17 个 ODDS 数据集、58 条 NAB 序列）。提供 PyPI/conda 安装，支持 Python 3.11–3.14，无需 JVM。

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

- 50+ 在线多变量与单变量检测器，逐点 fit_score_partial 接口
- 共形/SPOT 概率校准与阈值过滤生成告警
- 10 个漂移监测器与 prequential 流式评估
- 管道组合与 LODA.explain_partial() 特征归因

## 适用场景

- 对卫星遥测/传感器数据流实时检测异常
- 金融交易流水的亚毫秒级欺诈打分
- 服务器日志流与网络入侵流量的在线异常检测
- 对带概念漂移的时间序列做漂移自适应检测

## 场景标签

 · 领域:机器学习/异常检测

## 证据(README 行号)

> L7:  Streaming anomaly detection in Python for real-time telemetry, logs, transactions, and time series.
> L8:  PySAD scores and learns from each point as it arrives with bounded memory, calibrated alerts, drift handling, and p
> L167: Covers multivariate and univariate streams: robust/seasonal statistics (`MAD`, `SeasonalHybridESD`, `FluxEV`), for

## 星数曲线

```mermaid
xychart-beta
    title "selimfirat/pysad 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-25", "2026-12-03", "2026-12-07"]
    y-axis "stars" 313 --> 326
    line [314, 318, 319, 320, 321, 322, 321, 322, 323, 325]
```

2026-11-07 314 → 2026-12-07 325（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d61e43b41c50` · [字段定义](../../DATASET.md)*
