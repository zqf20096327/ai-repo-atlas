# EDF-Lab/ts-icl

⭐ 149 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/EDF-Lab/ts-icl) · [官网](https://edf-lab.github.io/ts-icl/) · 组织维护

**时间序列基础模型：零样本预测/插补/分类的 Python 库**

TS-ICL 是一个连续概率型时间序列基础模型库，通过上下文学习在单一零样本架构中统一预测与插补，并支持时间序列分类。提供 pip 安装、Hugging Face 模型权重与三个入门 Notebook。模型用 Perceiver 编码各通道、12 块 in-context 回归器，一次前向输出 99 个分位数；原生处理 NaN 与变长序列。要求 Python ≥ 3.12、PyTorch ≥ 2.5.1；权重与代码采用非商业许可。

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

- 单一零样本架构统一预测、插补与分类
- 一次前向预测 99 个分位数的概率输出
- 原生处理 NaN 值与变长序列，无需手动预处理
- 提供插补/预测/分类三个分步教程 Notebook

## 适用场景

- 对含缺失值的时间序列做零样本点预测与分位数预测
- 对逐点或成块缺失的序列做插补（可利用协变量）
- 在 UCR/UEA 数据集上提取表征做时间序列分类

## 场景标签

 · 领域:机器学习/时间序列

## 证据(README 行号)

> L12: **TS-ICL** is a continuous probabilistic Time Series Foundation Model (TSFM) that unifies **forecasting** and **imp
> L19: pip install tsicl
> L24: **Requirements:** Python ≥ 3.12, PyTorch ≥ 2.5.1

## 星数曲线

```mermaid
xychart-beta
    title "EDF-Lab/ts-icl 星数(近 8 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-25", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 129 --> 148
    line [130, 131, 132, 138, 141, 142, 144, 147]
```

2026-11-17 130 → 2026-12-16 147（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5d67b36851cf` · [字段定义](../../DATASET.md)*
