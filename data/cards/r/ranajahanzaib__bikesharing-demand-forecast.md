# ranajahanzaib/bikesharing-demand-forecast

⭐ 3 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/ranajahanzaib/bikesharing-demand-forecast) · 个人维护

**面向市政共享单车需求预测的开源预测与评估平台**

本地运行的自行车共享需求预测与评估平台：Go 流式摄取服务下载运营商行程数据，Rust/Polars 流水线校验并规范化为 Parquet，Python 特征注册表生成滞后/滚动/日历特征，训练 Ridge、LightGBM、XGBoost、CatBoost 及多种统计基线模型，以滚动起点扩展窗口回测评估 MAE/RMSE/WAPE/MASE 等指标，并通过本地回环 Go 服务器提供浏览器研究工作台查看图表与导出 CSV。不附带数据集、预训练权重或云服务，全部计算在本地完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型预测引擎：8 种统计基线加 Ridge/LightGBM/XGBoost/CatBoost
- 滚动起点扩展窗口回测，零前瞻泄漏
- Rust 批量推理 CLI，无需 Python 运行时依赖
- 站点-区-城市层级自下而上调和与自上而下分配

## 适用场景

- 对共享单车行程数据做可复现的需求预测分析
- 在严格时间序验证下比较多种预测模型
- 本地可视化检查回测结果与预测点并导出 CSV
- 结合加拿大 ECCC 历史气象数据丰富特征

## 场景标签

 · 领域:交通出行/时间序列预测

## 证据(README 行号)

> L5: Bikesharing Demand Forecast is an open-source forecasting and evaluation platform designed for reproducible municipa
> L17: - **Strict Temporal Validation:** Expanding-window rolling-origin backtesting ensuring zero lookahead leakage, eval
> L9: > **Research status:** This project provides a local forecasting and evaluation workflow. It does not include a bund

## 星数曲线

```mermaid
xychart-beta
    title "ranajahanzaib/bikesharing-demand-forecast 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `b40f10240074` · [字段定义](../../DATASET.md)*
