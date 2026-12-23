# selimfirat/pysad

⭐ 328 · Python · BSD-3-Clause · 推送 2026-12-22 · [GitHub](https://github.com/selimfirat/pysad) · [官网](https://pysad.readthedocs.io/en/stable/) · 个人维护 · 中文 README

**Python 流式异常检测库：单遍在线为遥测/日志/交易打分**

纯 Python/NumPy 的流式异常检测库，提供 50+ 单变量与多变量在线检测器（LODA、RRCF、Half-Space Trees、xStream、DAMP、SAND 等），逐点评分并学习，内存有界；通过共形校准器（ConformalProbabilityCalibrator/SPOT）把原始分数映射为概率并触发告警，含漂移自适应与 prequential 评估，另提供 DrainLogParser 日志解析、explain_partial 特征归因、Kafka/Polars/PyOD/River/scikit-learn 适配层，可选 Rust 内核加速并附 pysad-live Web 仪表盘与 WASM Playground。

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

- 50+ 单遍在线检测器，逐点 fit_score_partial，内存有界
- 共形校准把分数映射到 [0,1] 并按阈值告警
- 可选 Rust 内核（pip install pysad[kernels]）与 WASM 包
- 与 Kafka/Polars/PyOD/River/scikit-learn 的流式适配层

## 适用场景

- 对卫星遥测多通道数据流逐点检测异常
- 交易流水毫秒级打分并做实时特征归因
- 在线解析非结构化日志行并识别异常序列
- KDD/NAB 等流数据上做网络入侵检测

## 场景标签

 · 领域:机器学习/异常检测

## 证据(README 行号)

> L7:  Streaming anomaly detection in Python for real-time telemetry, logs, transactions, and time series.
> L8:  Score and learn from each point in one pass with bounded memory, calibrated alerts, drift handling, and prequential

## 星数曲线

```mermaid
xychart-beta
    title "selimfirat/pysad 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-23"]
    y-axis "stars" 320 --> 329
    line [321, 322, 323, 325, 326, 327, 328, 328]
```

2026-11-24 321 → 2026-12-23 328（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `778bdde07e42` · [字段定义](../../DATASET.md)*
