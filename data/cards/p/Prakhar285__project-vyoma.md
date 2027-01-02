# Prakhar285/project-vyoma

⭐ 3 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Prakhar285/project-vyoma) · [官网](https://project-vyoma.streamlit.app/) · 组织维护

**面向应急机构的多灾种监测预警仪表盘**

基于 Python 与 Streamlit 构建的多灾种监测与早期预警控制台，为应急响应团队、区域灾害管理机构（SDMA/DDMA）与基础设施运营方整合 USGS 地震流、Open-Meteo 气象、NASA FIRMS 热点及 NDWI/NBR 光谱变化检测。核心机制为 Recall 调优的 150 棵树 Random Forest（6 特征融合卫星与气象信号），输出四级可解释风险分层与特征归因。断网时自动回退至本地缓存与离线归档模式。原型阶段光学分析使用本地 .npy 标定瓦片，训练数据为仿真基线而非多年历史档案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- NDWI 洪水淹没与 NBR 烧伤疤痕的 NumPy 向量化光谱变化检测
- Recall 调优 Random Forest 输出四级风险层与特征重要性归因
- 300 秒 feed 缓存与离线归档切换，带 live/cached 来源徽章
- 6 滑杆 What-If 压力模拟器与一键灾害场景预设

## 适用场景

- 为区域灾害管理机构整合地震、气象与卫星热点数据
- 在野外网络不佳时继续查看缓存的灾害情报
- 用 What-If 模拟器推演极端降雨或火灾场景的风险变化

## 场景标签

 · 领域:灾害管理/遥感

## 证据(README 行号)

> L11: **Project Vyoma** unifies live global seismic streams, point meteorological forecasts, active satellite thermal hot
> L17: - **III. Risk Observatory (ML Inference & What-If Simulator):** Real-time risk scoring driven by Tab I live telemet

## 星数曲线

```mermaid
xychart-beta
    title "Prakhar285/project-vyoma 星数(近 2 点)"
    x-axis ["2026-12-27", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e744b4f66a64` · [字段定义](../../DATASET.md)*
