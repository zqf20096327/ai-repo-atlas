# EDF-Lab/ts-icl

⭐ 151 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/EDF-Lab/ts-icl) · [官网](https://edf-lab.github.io/ts-icl/) · 组织维护

**时间序列基础模型：零样本预测、填补与分类**

连续概率时间序列基础模型，在单一零样本架构中统一预测与填补，并提供时间序列分类的通用表示。模型由 Perceiver 编码器与 12 块 in-context 回归器组成，线性分位数头一次前向输出 99 个分位数；原生处理 NaN 与变长序列，无需手工预处理。通过 PyPI 安装，权重托管在 Hugging Face，代码与权重采用非商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一零样本架构统一 forecast/impute，并提供分类表示
- 一次前向输出 99 个分位数（0.01–0.99）
- 原生处理 NaN 值与变长序列，支持协变量输入
- 单检查点包含填补与预测两个专用组件

## 适用场景

- 对含缺失值、变长时间序列做零样本预测与填补
- 利用协变量改进预测（如电力价格预测加入负荷预报）
- 冻结模型抽取表示用于 UCR/UEA 时间序列分类

## 场景标签

 · 领域:机器学习/时间序列

## 证据(README 行号)

> L12: **TS-ICL** is a continuous probabilistic Time Series Foundation Model (TSFM) that unifies **forecasting** and **imp
> L35: `forecast` and `impute` return a `(point_prediction, quantile_predictions)` tuple, while `classify` returns predict

## 星数曲线

```mermaid
xychart-beta
    title "EDF-Lab/ts-icl 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 129 --> 153
    line [131, 132, 138, 141, 142, 144, 147, 149, 151, 151]
```

2026-11-20 131 → 2026-12-19 151（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `43a59c1a8d0b` · [字段定义](../../DATASET.md)*
