# raiyan-mahmud-git/dhaka-pm25-forecaster

⭐ 3 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/raiyan-mahmud-git/dhaka-pm25-forecaster) · [官网](https://dhaka-air-forecast.streamlit.app/) · 个人维护

**为达卡居民提供未来24/48小时PM2.5逐时预报的机器学习应用**

端到端机器学习项目：以 Open-Meteo 模式化天气与日历特征为输入，用 LightGBM 模型输出达卡 Darussalam 站未来 24h/48h 逐时 PM₂.₅ 估计，汇总为日均值与四个六小时时段，并附经共形校准的约 80% 覆盖区间；天气不可用时回退到季节基线。通过 Streamlit 提供 Web 应用与在线 demo，本地用 pip 安装依赖后运行；训练需从 Mendeley Data 下载 CAMS-BD 数据集。README 明确列出验证范围与多项局限。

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

- 24h/48h 逐时 PM₂.₅ 预报，汇总为日均值与四个时段
- 共形校准的不确定区间（约 80% 覆盖）
- 天气数据缺失时回退季节基线
- 可选 OpenAQ 监测站对比与预报台账工作流

## 适用场景

- 查看达卡未来 24/48 小时的 PM2.5 走势与不确定范围
- 复现数据清洗、特征准备与模型训练流程
- 自部署一份达卡空气质量预报仪表盘

## 场景标签

 · 领域:环境/空气质量预测

## 证据(README 行号)

> L3: An end-to-end machine-learning project that forecasts hourly **PM₂.₅ (µg/m³)** in Dhaka 24 and 48 hours ahead, then 
> L15: 1. Open-Meteo forecast weather and calendar features feed the live weather/calendar-only model.
> L50: python -m streamlit run streamlit_app.py

## 星数曲线

```mermaid
xychart-beta
    title "raiyan-mahmud-git/dhaka-pm25-forecaster 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `37de254131c8` · [字段定义](../../DATASET.md)*
