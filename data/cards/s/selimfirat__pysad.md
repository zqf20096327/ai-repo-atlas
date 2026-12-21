# selimfirat/pysad

⭐ 328 · Python · BSD-3-Clause · 推送 2026-12-19 · [GitHub](https://github.com/selimfirat/pysad) · [官网](https://pysad.readthedocs.io/en/stable/) · 个人维护

**Python 流式异常检测库：单遍实时评分数据流异常点**

PySAD 是面向实时遥测、日志、交易与时序数据的流式异常检测 Python 库，提供 50+ 在线单变量/多变量检测器（LODA、RRCF、Half-Space Trees、xStream、DAMP、SAND 等），每点单遍评分与学习，内存有界。通过 Conformal/SPOT 校准器将原始分数映射为概率以产生告警，支持漂移自适应、DrainLogParser 日志解析、特征归因解释与 prequential 评估。核心为纯 Python/NumPy，可选 Rust 内核加速；另提供 pysad-live CLI、Web 仪表盘与 WebAssembly Playground。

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

- 50+ 在线检测器与单遍（one-pass）评分-学习流水线
- Conformal/SPOT 概率校准将原始分数转为可告警阈值
- DrainLogParser 在线解析日志并检测异常序列
- 可选 Rust 内核（pip install "pysad[kernels]"）与 WASM 包

## 适用场景

- 对航天器遥测、工业传感器数据做实时异常检测
- 对交易流做亚毫秒级欺诈评分并解释告警特征
- 在线解析服务器日志检测异常序列（AIOps）
- 对网络流量包流或图边流做入侵检测

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7:  Streaming anomaly detection in Python for real-time telemetry, logs, transactions, and time series.
> L43: pip install pysad             # pure Python / NumPy core (zero JVM)

## 星数曲线

```mermaid
xychart-beta
    title "selimfirat/pysad 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-21"]
    y-axis "stars" 320 --> 329
    line [321, 322, 323, 325, 326, 327, 328, 328]
```

2026-11-22 321 → 2026-12-21 328（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `8f34606954f9` · [字段定义](../../DATASET.md)*
