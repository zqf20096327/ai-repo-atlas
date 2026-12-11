# selimfirat/pysad

⭐ 326 · Python · BSD-3-Clause · 推送 2026-12-10 · [GitHub](https://github.com/selimfirat/pysad) · [官网](https://pysad.readthedocs.io/en/stable/) · 个人维护

**Python 流式异常检测库：逐点在线学习与打分**

面向实时遥测、日志、交易与时序数据的流式异常检测 Python 库，逐点打分与学习，内存有界。提供 50+ 多元/单变量在线检测器（LODA、RobustRandomCutForest、HalfSpaceTrees、xStream、DAMP、SAND 等），配 conformal 概率校准与阈值过滤生成告警、漂移自适应检测器，以及 prequential 评估工具（AUROC 等指标与流回放器）。支持用 `|` 组合预处理、检测、校准的管道，与 PyOD、River、scikit-learn 互操作。pip/conda 安装，核心检测器无 JVM 依赖。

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

- 50+ 多元与单变量在线检测器，逐点 fit/score 更新
- Conformal/SPOT 概率校准与阈值过滤生成二值告警
- 10 个漂移监控器与漂移自适应检测器
- 管道用 `|` 组合，含 DrainLogParser 在线日志解析与 LODA 特征归因

## 适用场景

- 对 Kafka 消费流逐点做实时异常打分与告警
- 检测卫星遥测、服务器日志中的概念漂移异常
- 信用卡交易亚毫秒级欺诈打分并解释告警特征
- 在 17 个 ODDS / 58 条 NAB 序列上做 prequential 评估

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7:  Streaming anomaly detection in Python for real-time telemetry, logs, transactions, and time series.
> L8:  PySAD scores and learns from each point as it arrives with bounded memory, calibrated alerts, drift handling, and p
> L160: Batch detectors train on a fixed dataset. Streaming detectors update as points arrive, without waiting for a compl

## 星数曲线

```mermaid
xychart-beta
    title "selimfirat/pysad 星数(近 10 点)"
    x-axis ["2026-11-12", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-25", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 318 --> 327
    line [319, 320, 321, 322, 321, 322, 323, 325, 326, 326]
```

2026-11-12 319 → 2026-12-11 326（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `7ab511898abb` · [字段定义](../../DATASET.md)*
