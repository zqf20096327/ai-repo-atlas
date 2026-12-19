# sktime/skpro

⭐ 345 · Python · BSD-3-Clause · 推送 2026-12-12 · [GitHub](https://github.com/sktime/skpro) · [官网](https://skpro.readthedocs.io/en/latest) · 组织维护

**Python 表格概率回归与生存预测的统一框架**

skpro 是一个用于监督式概率预测的 Python 库，由 sktime 社区维护，采用 BSD 3-clause 开源协议。它提供与 scikit-learn/scikit-base 兼容的接口，覆盖表格概率回归（区间、分位数、分布预测）、时间到事件/生存预测、概率预测评估指标（pinball loss、CRPS 等），以及将 sklearn 回归器转换为概率回归器的 reduction 方法（bootstrap、conformal）。支持流水线构建与基于概率指标的超参调优，提供以 pandas.DataFrame 为值域的符号化概率分布对象。通过 pip 安装。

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

- 表格概率回归：区间、分位数与分布预测
- 实例级生存分布的时间到事件预测
- 概率预测评估指标（pinball loss、CRPS、生存损失等）
- bootstrap/conformal reduction 将 sklearn 回归器转为概率回归器

## 适用场景

- 为表格数据生成带不确定性量化的回归预测
- 做生存分析与时序到事件建模
- 用 CRPS 等指标评估概率预测质量
- 把现有 sklearn 回归器扩展为概率输出

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: `skpro` is a library for supervised probabilistic prediction in python.
> L6: * tabular **supervised regressors for probabilistic prediction** - interval, quantile and distribution predictions
> L54: Our objective is to enhance the interoperability and usability of the AI model ecosystem:

## 星数曲线

```mermaid
xychart-beta
    title "sktime/skpro 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-19"]
    y-axis "stars" 338 --> 346
    line [339, 340, 341, 342, 341, 343, 344, 345, 345]
```

2026-11-20 339 → 2026-12-19 345（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `21616acc3205` · [字段定义](../../DATASET.md)*
