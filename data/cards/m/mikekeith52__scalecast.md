# mikekeith52/scalecast

⭐ 357 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/mikekeith52/scalecast) · 个人维护

**面向实践者的 Python 时间序列预测库，统一多库模型接口**

Scalecast 通过 Forecaster 与 MVForecaster 两个接口，将 scikit-learn、statsmodels、tensorflow、neuralforecast 等库的模型统一到同一预测工作流中，覆盖单变量与多变量建模。提供自动滞后项/趋势/季节性选择、网格搜索与时间序列交叉验证、变换-还原流水线与回测、模型堆叠、迁移学习及绘图输出。基础包经 pip/uv 安装即可运行，LSTM、prophet 等模型需按可选依赖额外安装，且可选依赖在新版本前可能未经测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口调用 scikit-learn/statsmodels/tensorflow/neuralforecast 等库的预测模型
- auto_Xvar_select 自动选择滞后项、趋势与季节性协变量
- 支持变换-还原-回测流水线、模型堆叠与跨对象迁移学习
- 单变量（Forecaster）与多变量（MVForecaster）建模及置信区间工具

## 适用场景

- 对含缺失值或需要动态变换的时间序列做预测建模
- 带交叉验证的模型验证与概念验证实验
- 学术研究中的时间序列预测方法实现
- 对多条序列进行批量预测与模型堆叠

## 场景标签

 · 领域:数据科学/时间序列预测

## 证据(README 行号)

> L7: Scalecast helps you forecast time series. It is especially good in the following use cases:
> L23: Uniform ML modeling (with models from a diverse set of libraries, including scikit-learn, neuralforecast, statsmode
> L31: 1. **Easy LSTM Modeling:** setting up an LSTM model for time series using tensorflow is hard. Using scalecast, it's

## 星数曲线

```mermaid
xychart-beta
    title "mikekeith52/scalecast 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-13", "2026-12-19", "2026-12-26", "2026-12-29"]
    y-axis "stars" 353 --> 358
    line [354, 355, 356, 357, 357]
```

2026-11-30 354 → 2026-12-29 357（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `518572b0df77` · [字段定义](../../DATASET.md)*
