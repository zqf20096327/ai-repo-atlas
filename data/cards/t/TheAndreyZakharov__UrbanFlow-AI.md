# TheAndreyZakharov/UrbanFlow-AI

⭐ 17 · Jupyter Notebook · Apache-2.0 · 推送 2026-06-28 · [GitHub](https://github.com/TheAndreyZakharov/UrbanFlow-AI) · 个人维护

**面向城市交通研究者：从真实 OSM 区域生成 3D 交通仿真并训练 AI 信号控制**

Web 应用：用户在地图上选择真实 OpenStreetMap 区域，后端导入 OSM 数据并生成 SUMO 微观交通场景，前端以 React/Three.js 渲染 3D 城市，仿真车辆、行人、公交与有轨电车。交通灯可在 SUMO 自动、固定周期或 UrbanFlow AI 控制三种模式间切换，AI 模式加载保存的 JSON checkpoint 策略并经 TraCI 控制真实信号灯；训练面板提供可视化训练循环、指标奖励计算、模型注册表与生成的 Jupyter 笔记本。定位为技术/教育/科研原型（L33）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从 OSM 区域一键生成 SUMO 微观交通仿真与浏览器 3D 场景
- AI 控制器经 TraCI 实时接管 SUMO 交通灯相位
- 可视化训练循环，奖励来自 SUMO 指标，产出 JSON checkpoint 与训练历史文件
- 道路事件编辑器：封路、施工、事故点与自动随机事件

## 适用场景

- 测试真实城市路网在不同交通负荷与事件下的表现
- 对比不同信号灯控制策略的拥堵指标
- 研究与教学场景中的 SUMO 交通仿真与 AI 控制实验

## 场景标签

`科研工具` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L10: UrbanFlow AI is a web application for 3D traffic simulation on real OpenStreetMap areas.
> L12: The project imports real OSM data, builds a browser-based 3D city scene, generates a SUMO traffic scenario, runs mi
> L226: - `UrbanFlow AI control` — UrbanFlow AI loads the latest saved JSON checkpoint model and controls SUMO traffic lig

## 星数曲线

```mermaid
xychart-beta
    title "TheAndreyZakharov/UrbanFlow-AI 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-12", "2026-12-18", "2026-12-24"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-07 15 → 2026-12-24 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ef198d163b9f` · [字段定义](../../DATASET.md)*
