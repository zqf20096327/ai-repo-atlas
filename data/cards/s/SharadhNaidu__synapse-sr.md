# SharadhNaidu/synapse-sr

⭐ 19 · Python · CC0-1.0 · 推送 2026-12-16 · [GitHub](https://github.com/SharadhNaidu/synapse-sr) · [官网](https://sharadhnaidu.github.io/synapse-sr/) · 组织维护

**将 Sentinel-2 影像从 10 m 超分到 2 m 的 Python 库**

读取 Sentinel-2 L2A 影像并输出 2.0 m 分辨率的红/绿/蓝/近红外 GeoTIFF，保持 CRS 与范围一致。机制上用仪器物理模型约束网络输出（x_hat = x_base + P_N(delta)），附带逐像素支持图与校准不确定度。提供 Flash（~0.6M 参数 CNN，CPU 约 1 秒/1.28 km 场景）与 Pro（14.4M 参数 Mamba，推荐 GPU）两个模型，含 CLI（--fetch 下载并运行、--cog 批量输出 COG）与索引/变化检测接口（NDVI、NDWI、NBR 等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 物理一致性约束：网络不能与传感器测量矛盾
- 逐像素信任图与校准不确定度输出
- Flash（任意 CPU）与 Pro（Mamba/GPU）两种模型可选
- 支持 NDVI/SAVI/NDWI/NBR 等指数与变化检测接口

## 适用场景

- 把免费 Sentinel-2 影像增强到 2 m 分辨率做作物监测
- 城市建筑与道路的 2 m 级分析
- 洪水淹没范围与火烧迹地的变化评估
- 在笔记本或离线环境运行超分辨率推理

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L22: **synapse-sr** turns a Sentinel-2 L2A scene into a 2.0 m red / green / blue / near-infrared GeoTIFF. A physical mod
> L93: |Network|~0.6 M-parameter re-parameterised CNN, distilled from Pro|14.4 M-parameter state-space (Mamba) model|

## 星数曲线

```mermaid
xychart-beta
    title "SharadhNaidu/synapse-sr 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-26"]
    y-axis "stars" 14 --> 20
    line [15, 17, 18, 19, 19]
```

2026-11-27 15 → 2026-12-26 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bb5ffd075727` · [字段定义](../../DATASET.md)*
