# mnarulabuilds/WeatherAI

⭐ 30 · Python · 推送 2026-12-19 · [GitHub](https://github.com/mnarulabuilds/WeatherAI) · 个人维护

**神经网络天气分类与特征预测的 Python 桌面应用**

读取 1997–2015 年的 WeatherYYYY.txt 日度历史记录（每行含偏置项、11 个数值特征与 4 位类别码），用神经网络完成四类天气分类（雷暴/雨/雾/晴）并外推一年内的特征轨迹。提供 CustomTkinter 桌面界面与 CLI 两个入口，采用时序留出评估（MAE、R²、分类准确率），pytest 覆盖率门禁 ≥90%。仅本地桌面运行，无服务器部署；训练要求指定年份范围的数据文件齐全。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向量化数据集构建、float32 特征、Adam + early stopping 的 ML 流水线
- 最终拟合前的时序留出评估（MAE、R²、分类准确率）
- CustomTkinter 桌面界面与 CLI 双入口
- pytest 覆盖率门禁 ≥90%

## 适用场景

- 把历史天气记录分类为雷暴/雨/雾/晴四类
- 基于二十年数据外推一年内的天气特征轨迹
- 本地桌面界面查看指标与预测结果

## 场景标签

 · 领域:机器学习/天气预测

## 证据(README 行号)

> L3: Production-oriented Python application for weather feature prediction and classification using neural networks. The 
> L9: - **Desktop studio UI** — CustomTkinter dashboard with metrics, activity log, theme toggle, and cross-platform plot 
> L66: See ARCHITECTURE.md for the temporal hold-out, class codes, limitations, and local packaging/run notes. This is a d

## 星数曲线

```mermaid
xychart-beta
    title "mnarulabuilds/WeatherAI 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-21 30 → 2026-12-20 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `df196a38b56a` · [字段定义](../../DATASET.md)*
