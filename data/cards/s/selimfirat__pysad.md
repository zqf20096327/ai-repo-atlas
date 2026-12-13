# selimfirat/pysad

⭐ 326 · Python · BSD-3-Clause · 推送 2026-12-12 · [GitHub](https://github.com/selimfirat/pysad) · [官网](https://pysad.readthedocs.io/en/stable/) · 个人维护 · 中文 README

**Python 流式异常检测库：单遍实时打分与校准告警**

PySAD 是 Python 流式异常检测库，对实时遥测、日志、交易与时序数据逐点打分并在线学习，内存有界。提供 50+ 多元/单变量在线检测器（LODA、RRCF、Half-Space Trees、xStream、DAMP、SAND、MIDAS 等）、10 个漂移监测器，用 conformal/SPOT 等校准器把原始分数映射到 [0,1] 并配阈值过滤器输出告警，内置 prequential 评估与 17 个 ODDS、58 个 NAB 数据集回放。支持与 PyOD、River、scikit-learn、CapyMoa 的适配器；核心检测器纯 NumPy/SciPy 实现，无需 JVM。经 pyOpenSci 同行评审。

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

- 50+ 单遍在线检测器覆盖统计、森林/草图、子序列与图流
- Conformal/SPOT 概率校准与动态阈值过滤器输出可解释告警
- 用 | 组合预处理、检测、校准的管道语法与 LODA 特征归因
- 与 PyOD/River/scikit-learn/CapyMoa 的适配器，核心零 JVM 依赖

## 适用场景

- 对卫星遥测、服务器日志、交易流逐点做实时异常打分
- 金融交易毫秒级欺诈检测并给出特征归因
- 在概念漂移的传感器流上做漂移自适应检测
- 用 NAB/ODDS 数据集对检测器做 prequential 基准评估

## 场景标签

 · 领域:机器学习/异常检测

## 证据(README 行号)

> L7:  Streaming anomaly detection in Python for real-time telemetry, logs, transactions, and time series.
> L160: Batch detectors train on a fixed dataset. Streaming detectors update as points arrive, without waiting for a compl
> L168: Covers multivariate and univariate streams: robust/seasonal statistics (`MAD`, `SeasonalHybridESD`, `FluxEV`), for

## 星数曲线

```mermaid
xychart-beta
    title "selimfirat/pysad 星数(近 10 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-25", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-13"]
    y-axis "stars" 318 --> 327
    line [319, 320, 321, 322, 321, 322, 323, 325, 326, 326]
```

2026-11-14 319 → 2026-12-13 326（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `841ea564050f` · [字段定义](../../DATASET.md)*
