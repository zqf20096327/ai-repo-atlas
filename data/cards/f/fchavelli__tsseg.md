# fchavelli/tsseg

⭐ 25 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/fchavelli/tsseg) · [官网](https://fchavelli.github.io/tsseg) · 组织维护

**给数据科学家的时间序列分段工具库：变点/状态/在线检测**

提供 scikit-learn 风格 API 的 Python 时间序列分段库，覆盖 50 个检测器，回答三类问题：变点在何处、每点属于哪个可复现状态、在线何时告警。输入 NumPy 数组、pandas Series 或 DataFrame，检测器统一接口、统一指标（F1、Covering、ARI、SMS）评估，含引导/非引导两种模式；部分神经网络或重型检测器需安装可选依赖（PyTorch、Prophet 等）。基于 AGPL-3.0 发布，部分内置算法再分发许可状态未核实。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50 个检测器（28 离线变点、12 在线、10 状态）统一在同一 API 下
- scikit-learn 风格 fit_predict 接口，支持 NumPy/pandas 输入
- 附带评估指标集（Covering、ARI、SMS 等）与 TSB-SEG 基准（592 条序列）
- 浏览器内交互式 demo 与 Colab/Binder notebook，无需本地安装

## 适用场景

- 对人体活动、生理等多元传感器记录做分段与状态标注
- 工业/能源监测中在线检测工况变化并触发告警
- 比较和评估不同变点检测方法的表现

## 场景标签

 · 领域:时序分析/机器学习工具库

## 证据(README 行号)

> L5:  Change points, recurring states and online alarms: 50 detectors behind one scikit-learn-style API
> L22:  Published at ECML-PKDD 2026 (Demo Track, Naples): tsseg: An Interactive Toolkit for Time Series Segmentation, Lect
> L38: The detectors, from classic methods to neural networks, are used in the same way

## 星数曲线

```mermaid
xychart-beta
    title "fchavelli/tsseg 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-26"]
    y-axis "stars" 18 --> 26
    line [19, 20, 21, 23, 24, 25, 25]
```

2026-11-27 19 → 2026-12-26 25（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3b33c7b13345` · [字段定义](../../DATASET.md)*
