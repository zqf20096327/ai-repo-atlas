# mnarulabuilds/WeatherAI

⭐ 30 · Python · 推送 2026-12-20 · [GitHub](https://github.com/mnarulabuilds/WeatherAI) · 个人维护

**神经网络天气分类与特征预测的桌面应用**

Python 应用，用神经网络对天气做四分类（雷暴/雨/雾/晴），并基于 1997–2015 历史数据做逐年特征轨迹预测。训练流程采用向量化数据集构建、float32 特征、Adam 优化器与 early stopping；评估在最终拟合前先做时间留出（MAE、R²、分类准确率）。提供 CustomTkinter 桌面界面与 CLI 两个入口，带 ≥90% 覆盖率的 pytest 测试套件；仅桌面形态，无服务器部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四分类编码（0001/0010/0100/1000）与逐年特征预测
- 时间留出评估后再做最终拟合（MAE、R²、准确率）
- CustomTkinter 桌面仪表盘与 CLI 双入口
- pytest 覆盖率 ≥90% 门禁

## 适用场景

- 对每日天气记录做雷暴/雨/雾/晴分类
- 基于历史数据预测未来一年的天气特征走势
- 作为第一个机器学习项目的参考实现

## 场景标签

 · 领域:机器学习/气象预测

## 证据(README 行号)

> L3: Production-oriented Python application for weather feature prediction and classification using neural networks. The 
> L9: - **Desktop studio UI** — CustomTkinter dashboard with metrics, activity log, theme toggle, and cross-platform plot 

## 星数曲线

```mermaid
xychart-beta
    title "mnarulabuilds/WeatherAI 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-26 30 → 2026-12-25 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9056c5ba2ca0` · [字段定义](../../DATASET.md)*
