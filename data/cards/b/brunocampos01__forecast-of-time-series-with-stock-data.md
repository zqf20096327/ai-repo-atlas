# brunocampos01/forecast-of-time-series-with-stock-data

⭐ 38 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/brunocampos01/forecast-of-time-series-with-stock-data) · 个人维护 · 中文 README

**金融市场时间序列预测技术比较研究仓库（VALE3/IBOVESPA）**

UFSC 2020/2 学期研究项目的公开仓库，目标是比较金融市场时间序列的多种预测技术并使结果可复现。流程为：对 VALE3 与 IBOVESPA 原始 CSV 数据做清洗与探索，再按顺序运行 4 个 notebook，分别实现 AR/ARIMA/SARIMA 统计模型、Random Forest 与 SVR 机器学习模型、以及 LSTM 深度学习模型，并输出各预测器的对比结果。要求 Python 3.9.7，通过 pip 安装锁定哈希的依赖，Windows 需开启长路径后再克隆。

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

- 覆盖计量经济学、机器学习、深度学习三类共 7 种预测技术（AR/ARIMA/SARIMA/RF/SVR/LSTM）
- 以有序 notebook 组织从数据清洗到模型训练与对比的完整流程
- 数据与结果以仓库形式公开，目标为研究可复现

## 适用场景

- 复现或学习股票时间序列预测的对比实验流程
- 在 VALE3/IBOVESPA 数据上运行 ARIMA、SVR、LSTM 等模型
- 作为时间序列预测课程或研究的代码参考

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L17: Compare the main prediction techniques for TS (time series) in the financial market context.
> L22: 3. Define the most appropriate algorithms to be implemented targeting the econometric, Machine Learning, and Deep L
> L54: Run the notebooks from the `notebooks/` folder, in order:

## 星数曲线

```mermaid
xychart-beta
    title "brunocampos01/forecast-of-time-series-with-stock-data 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-22", "2026-12-24"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-12-13 37 → 2026-12-24 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `58e02b792928` · [字段定义](../../DATASET.md)*
