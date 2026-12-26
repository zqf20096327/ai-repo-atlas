# fchavelli/tsseg

⭐ 25 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/fchavelli/tsseg) · [官网](https://fchavelli.github.io/tsseg) · 组织维护

**时间序列分割 Python 库：统一 API 提供 50 种检测器**

面向时间序列分割任务的 Python 库，围绕三个问题组织：变点检测（输出分段起始索引）、状态检测（输出逐点状态标签）、在线检测（逐点到达时的告警事件）。50 个检测器从经典统计方法到神经网络统一在 scikit-learn 风格 API 之下，支持 NumPy 数组、pandas Series/DataFrame 输入，提供 F1、Covering、ARI、SMS 等评估指标与 TSB-SEG 基准。核心轻量安装，部分检测器需 Numba、PyTorch、Prophet 等可选扩展；许可证为 AGPL-3.0，且多个内嵌组件的再分发许可未经验证。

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

- 50 个检测器统一 scikit-learn 风格 API，覆盖变点、状态、在线三类任务
- 支持 guided/non-guided 两种模式（已知或未知分段数）
- 内置 F1、Covering、ARI、SMS 等指标与 TSB-SEG 基准（26 检测器、592 序列）
- 浏览器交互式 demo 与 Colab/Binder notebook

## 适用场景

- 对传感器或生理信号记录做变点与状态分割
- 按统一指标横向评估多种分割算法
- 对流式数据在线检测行为变化并告警

## 场景标签

 · 领域:机器学习/时间序列分析

## 证据(README 行号)

> L5:  Change points, recurring states and online alarms: 50 detectors behind one scikit-learn-style API
> L38: The detectors, from classic methods to neural networks, are used in the same way
> L45: pip install "tsseg[accelerators]"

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1f15af6b09d5` · [字段定义](../../DATASET.md)*
