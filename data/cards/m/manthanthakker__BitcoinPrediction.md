# manthanthakker/BitcoinPrediction

⭐ 101 · Jupyter Notebook · MIT · 推送 2026-12-29 · [GitHub](https://github.com/manthanthakker/BitcoinPrediction) · 个人维护

**比特币价格预测研究工具：离线回测多种时序模型并输出预测**

以 Python CLI 提供的比特币日度价格预测研究流水线：从数据提供方摄取 OHLCV 并缓存为 CSV，随后在扩展窗口上回测 persistence、移动平均、随机森林、ARIMA、LSTM 等模型，评估 USD MAE/RMSE 与方向准确率；另支持 XGBoost/LightGBM 的 1/7 天预测与 TreeSHAP 解释、GARCH 波动率区间，以及可选本地运行 Amazon Chronos-Bolt。结果通过本地只读 API 与纯 HTML/SVG 仪表盘展示，并含纸面模拟交易。仅限离线研究，无实盘交易或券商接入。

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

- 扩展窗口回测多模型（RF/ARIMA/LSTM/XGBoost/LightGBM/GARCH/Chronos）
- 防泄漏设计：仅用预测源点已知数据拟合，purge 跨界标签
- 本地只读 API 与仪表盘展示预测、误差带与模型排行榜
- TreeSHAP 局部解释与 Platt 概率校准

## 适用场景

- 对比多种模型在历史比特币数据上的预测误差
- 在本地仪表盘查看预测值与经验误差区间
- 复现可追溯的时序预测基准实验

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L29: The maintained pipeline fits all selected models only on bars known at the forecast origin. It evaluates the next U
> L96: and converts them to USD; classification estimates positive-return probability.


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ba341f7bdaa8` · [字段定义](../../DATASET.md)*
