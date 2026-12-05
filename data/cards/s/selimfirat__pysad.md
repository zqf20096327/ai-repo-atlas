# selimfirat/pysad

⭐ 323 · Python · BSD-3-Clause · 推送 2026-12-04 · [GitHub](https://github.com/selimfirat/pysad) · [官网](https://pysad.readthedocs.io/en/stable/) · 个人维护

**Python 流式异常检测库：50+ 在线检测器逐点评分**

面向多变量与单变量数据流的在线异常检测库：每个数据点到达时即用 fit_partial/score_partial 评分与学习，提供 LODA、RRCF、Half-Space Trees、xStream、DAMP、SAND 等 50+ 检测器，配合 conformal/SPOT 校准器将分数归一到 [0,1] 并生成告警，内置 10 个漂移监测器与 prequential 评估工具（AUROC/AUPR）。可用 `|`/`&` 组合流水线，提供 LODA 特征归因解释，并与 PyOD、River、scikit-learn、CapyMoa 互操作；含 pysad-live CLI、MCP server 及可选 PyO3 Rust 内核。以 pip/conda 包发布，支持 Python 3.11–3.14。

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

- 50+ 在线检测器覆盖多变量/单变量流，逐点 fit/score 接口统一
- conformal/SPOT/高斯尾校准器将任意分数转为 [0,1] 概率并触发告警
- prequential 评估：17 个 ODDS 数据集、58 条 NAB 序列、ULB 信用卡欺诈数据回放
- 可选 PyO3 Rust 内核加速 4 个检测器，缺失时自动回退 NumPy

## 适用场景

- 对传感器或日志流做逐点在线异常评分与告警
- 处理存在概念漂移的长时间序列监测
- 在 River/scikit-learn 现有流水线中嵌入流式异常检测
- 通过 MCP server 让 agent 调用异常检测工具

## 场景标签

 · 领域:机器学习/流式异常检测

## 证据(README 行号)

> L7:  Streaming anomaly detection in Python for multivariate and univariate data streams.
> L50: Batch detectors train on a fixed dataset. Streaming detectors update as points arrive, without waiting for a comple
> L54: Every detector learns from and scores one point at a time with `fit_partial`, `score_partial` and `fit_score_partia

## 星数曲线

```mermaid
xychart-beta
    title "selimfirat/pysad 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-25", "2026-12-03", "2026-12-05"]
    y-axis "stars" 313 --> 324
    line [315, 314, 318, 319, 320, 321, 322, 321, 322, 323, 323]
```

2026-11-02 315 → 2026-12-05 323（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `37a52ed48fe6` · [字段定义](../../DATASET.md)*
