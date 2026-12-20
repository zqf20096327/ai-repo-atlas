# TerraLabAI/QGIS_AI-Segmentation

⭐ 47 · Python · GPL-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/TerraLabAI/QGIS_AI-Segmentation) · [官网](https://terra-lab.ai/ai-segmentation) · 组织维护

**QGIS 影像 AI 分割插件：点击或点名地物生成矢量多边形**

TerraLab 开发的 QGIS 插件，将航拍/卫星影像中的地物转为可编辑矢量多边形，替代手工描绘。两种模式：Automatic 模式在 TerraLab 欧洲服务器上运行自有检测模型，圈定范围输入地物名称批量输出；Semi-Auto 模式点击地物加正负点生成轮廓，可选本地离线运行或云端。支持 GeoTIFF/JPG/PNG 与 WMS/XYZ 底图，导出 GeoPackage/Shapefile/GeoJSON。每月免费额度 1.5 km²（Automatic）+ 20 个对象（Semi-Auto），本地 Semi-Auto 不计数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Automatic 模式按名称批量检测地物并实时预览
- Semi-Auto 模式支持本地离线分割或云端运行，无需 GPU
- 输出前提供直角化、扩张收缩、简化、填洞等编辑工具
- 支持 GeoTIFF/JPG/PNG 影像与 WMS/XYZ 在线底图

## 适用场景

- 从正射影像/无人机影像中提取建筑轮廓多边形
- 在大范围内批量检测太阳能板或树木并导出矢量
- QGIS 内对分割结果直接编辑后导出 GeoPackage/Shapefile

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L13: AI Segmentation by TerraLab turns your imagery into vector polygons that replace tracing by hand. It uses its own d
> L15: - **Automatic mode**: draw a zone on your imagery, type the object ("buildings", "trees", "solar panels") and get e

## 星数曲线

```mermaid
xychart-beta
    title "TerraLabAI/QGIS_AI-Segmentation 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-27", "2026-12-02", "2026-12-20"]
    y-axis "stars" 44 --> 48
    line [45, 46, 47, 47]
```

2026-11-21 45 → 2026-12-20 47（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a68b700f736e` · [字段定义](../../DATASET.md)*
