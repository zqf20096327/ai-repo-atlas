# selimfirat/pysad

⭐ 328 · Python · BSD-3-Clause · 推送 2026-12-16 · [GitHub](https://github.com/selimfirat/pysad) · [官网](https://pysad.readthedocs.io/en/stable/) · 个人维护

**Python 流式异常检测库：逐点在线打分与告警**

针对实时遥测、日志、交易与时序数据的流式异常检测库，提供 50+ 多元/单变量在线检测器（LODA、RRCF、Half-Space Trees、xStream、DAMP、SAND 等），每个数据点到达时即时学习并打分，内存有界。通过 conformal/SPOT 等校准器将分数映射到 [0,1] 并生成二值告警，内置 10 种漂移监控与 prequential 评估工具，可用 `|` 组合预处理、检测、校准流水线，并提供 PyOD/River/scikit-learn/CapyMoa 适配器。核心检测器纯 NumPy/SciPy 实现，无需 JVM。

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

- 50+ 在线多变量/单变量检测器，逐点 fit/score 接口（fit_score_partial）
- Conformal/SPOT 概率校准与阈值过滤器生成统一量纲告警
- 10 种概念漂移监控与漂移自适应检测器
- prequential 评估与流重放工具（Kafka/CSV/Pandas/Polars 接入）

## 适用场景

- 对航天遥测、服务器日志流做逐点实时异常打分
- 交易系统亚毫秒级欺诈检测并解释告警特征
- 物联网多传感器流中处理概念漂移的在线检测
- 在 ODDS/NAB 等公开数据集上做流式检测器基准评测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7:  Streaming anomaly detection in Python for real-time telemetry, logs, transactions, and time series.
> L8:  PySAD scores and learns from each point as it arrives with bounded memory, calibrated alerts, drift handling, and p
> L160: Batch detectors train on a fixed dataset. Streaming detectors update as points arrive, without waiting for a compl

## 星数曲线

```mermaid
xychart-beta
    title "selimfirat/pysad 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 320 --> 329
    line [321, 322, 321, 322, 323, 325, 326, 327, 328, 328]
```

2026-11-18 321 → 2026-12-17 328（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `8d30a774f83f` · [字段定义](../../DATASET.md)*
