# fchavelli/tsseg

⭐ 25 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/fchavelli/tsseg) · [官网](https://fchavelli.github.io/tsseg) · 组织维护

**为时间序列分析者提供 50 种变点/状态/在线检测器的统一 Python 工具库**

scikit-learn 风格 API 的时间序列分割 Python 库，收录 50 个检测器（28 个离线变点、12 个在线检测、10 个状态检测，含经典统计方法与神经网络），统一以 fit_predict 接口调用，输入接受 NumPy 数组、pandas Series/DataFrame。提供 F1、Covering、ARI、SMS 等评估指标、交互式分类法选择器、浏览器内在线 demo、Colab/Binder 示例，并关联 TSB-SEG 基准（592 条序列、8 个数据集）。部分检测器需安装 PyTorch/Prophet 等额外依赖；代码为 AGPL-3.0，捆绑的第三方组件许可情况部分未核实。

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

- 50 个检测器（含 PELT、BOCD、HMM、TIRE、Time2State 等）统一在一个 scikit-learn 风格 API 下
- 支持非引导与引导两种模式（自动确定或指定变点/状态数量）
- 内置 F1、Covering、ARI/WARI/WNMI、SMS 等评估指标
- 浏览器在线 demo 与 Colab/Binder 笔记本，无需本地安装即可试用

## 适用场景

- 对人体活动、生理、工业传感器等记录定位行为变化的时刻
- 检测周期性状态并判断其是否重现
- 数据流式到达时在线触发变化告警
- 对多种分割方法在同一基准与指标下做对比评估

## 场景标签

 · 领域:时间序列分析/机器学习

## 证据(README 行号)

> L5:  Change points, recurring states and online alarms: 50 detectors behind one scikit-learn-style API
> L32: |**Where** does the behaviour change?|change point detection|the indices where a new segment starts: `[580, 1125, 2
> L38: The detectors, from classic methods to neural networks, are used in the same way

## 星数曲线

```mermaid
xychart-beta
    title "fchavelli/tsseg 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-28"]
    y-axis "stars" 18 --> 26
    line [19, 20, 21, 23, 24, 25, 25]
```

2026-11-29 19 → 2026-12-28 25（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9a5d719e1c03` · [字段定义](../../DATASET.md)*
