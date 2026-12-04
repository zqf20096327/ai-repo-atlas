# selimfirat/pysad

⭐ 323 · Python · BSD-3-Clause · 推送 2026-12-03 · [GitHub](https://github.com/selimfirat/pysad) · [官网](https://pysad.readthedocs.io/en/stable/) · 个人维护 · 中文 README

**Python 流式异常检测库：逐点打分学习，50+ 在线检测器**

面向多元与单变量数据流的在线异常检测库：每个到达的数据点即时打分与学习（fit_partial/score_partial），涵盖统计量、森林与草图、子序列、图等类别检测器及 10 种漂移监测器。通过 Conformal/SPOT 等校准器将任意原始分数归一到 [0,1] 并配合过滤器输出告警；提供流式回放器与逐点更新的 AUROC/AUPR 评估，支持用 | 和 & 组合管道、LODA 特征归因解释，并适配 PyOD、River、scikit-learn、CapyMoa。依赖 NumPy/SciPy/scikit-learn，核心无需 JVM。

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

- 50+ 在线检测器（LODA、RRCF、Half-Space Trees、xStream、DAMP、SAND 等）与 10 种漂移监测器
- Conformal/SPOT/高斯尾部校准器统一分数尺度并输出二元告警
- prequential 评估：17 个 ODDS 数据集、58 条 NAB 序列、信用卡欺诈数据集
- 可包装 PyOD 检测器、接入 River/scikit-learn/CapyMoa 管道，并提供 MCP server 与可选 PyO3 Rust 内核

## 适用场景

- 对传感器或日志流逐点做异常打分与告警
- 含概念漂移的数据流监测（入侵检测、欺诈检测场景）
- 在终端或浏览器仪表盘中实时观察流的异常分数
- 复现论文中流式检测算法的 prequential 基准对比

## 场景标签

`网络安全` `金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7:  Streaming anomaly detection in Python for multivariate and univariate data streams.
> L8:  PySAD scores and learns from each point as it arrives, with calibrated alerts, drift handling, and prequential eval
> L50: Batch detectors train on a fixed dataset. Streaming detectors update as points arrive, without waiting for a comple

## 星数曲线

```mermaid
xychart-beta
    title "selimfirat/pysad 星数(近 11 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-25", "2026-12-03", "2026-12-04"]
    y-axis "stars" 313 --> 324
    line [315, 314, 318, 319, 320, 321, 322, 321, 322, 323, 323]
```

2026-11-01 315 → 2026-12-04 323（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `77aceadff141` · [字段定义](../../DATASET.md)*
