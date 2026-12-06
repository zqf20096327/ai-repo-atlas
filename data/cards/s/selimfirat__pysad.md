# selimfirat/pysad

⭐ 323 · Python · BSD-3-Clause · 推送 2026-12-05 · [GitHub](https://github.com/selimfirat/pysad) · [官网](https://pysad.readthedocs.io/en/stable/) · 个人维护

**Python 流式异常检测库：逐点在线评分与漂移处理**

面向多变量与单变量数据流的在线异常检测库，每个数据点到达即通过 fit_partial/score_partial 评分并学习，无需完整数据集。包含 50+ 检测器（LODA、RRCF、Half-Space Trees、xStream、DAMP、SAND、MIDAS 等）、10 个漂移监测器，以及 conformal/SPOT/高斯尾校准器将任意原始分数归一化到 [0,1] 并配合过滤器输出告警。提供 prequential 评测工具、17 个 ODDS 与 58 个 NAB 数据集回放、管道组合符与 LODA 特征解释，另有 pysad-live CLI、Web 面板与 MCP server。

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

- 50+ 在线检测器覆盖统计、森林/草图、子序列、图方法与漂移监测
- conformal/SPOT/高斯尾校准器统一分数尺度并输出二值告警
- 通过 `|`、`&` 组合管道，LODA.explain_partial 解释异常特征
- 适配器桥接 PyOD、River、scikit-learn、CapyMoa 流水线

## 适用场景

- 对传感器或日志流逐点检测异常并触发校准告警
- 在含概念漂移的流数据上做在线入侵或欺诈检测
- 用 prequential 协议在 ODDS/NAB 数据集上评测检测器
- 通过 MCP 让 agent 客户端调用检测器与解释工具

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L7:  Streaming anomaly detection in Python for multivariate and univariate data streams.
> L54: Every detector learns from and scores one point at a time with `fit_partial`, `score_partial` and `fit_score_partia

## 星数曲线

```mermaid
xychart-beta
    title "selimfirat/pysad 星数(近 10 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-25", "2026-12-03", "2026-12-06"]
    y-axis "stars" 313 --> 324
    line [314, 318, 319, 320, 321, 322, 321, 322, 323, 323]
```

2026-11-06 314 → 2026-12-06 323（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2e8271125ffd` · [字段定义](../../DATASET.md)*
