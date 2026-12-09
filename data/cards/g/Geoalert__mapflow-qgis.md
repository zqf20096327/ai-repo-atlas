# Geoalert/mapflow-qgis

⭐ 35 · Python · 推送 2026-12-04 · [GitHub](https://github.com/Geoalert/mapflow-qgis) · [官网](https://docs.mapflow.ai/api/qgis_mapflow.html) · 组织维护

**QGIS 插件：在 QGIS 内用 AI 模型从影像提取建筑物、道路、林地等要素**

Geoalert 的 Mapflow 官方 QGIS 插件（4.0 版，Mapflow Next）：在 QGIS 内选择场景（建筑物、林地、道路、建筑高度等），插件自动配置模型与缩放，将卫星/航空/无人机影像（Mapbox/ArcGIS 底图、影像目录、GeoTIFF、XYZ 图层）交由 Mapflow 服务器处理，结果以带样式的图层返回，可编辑、导出为 GeoJSON。按面积与影像以 credits 计费，运行前显示价格。需 Mapflow 账号登录；支持 QGIS 3.28+ 与 QGIS 4；团队项目管理、审核与 API token 等功能在 Mapflow Web 端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 场景化任务预设模型、选项与缩放，也可自选模型
- 支持多种影像来源：底图、影像目录、GeoTIFF、XYZ 图层
- 结果以带样式的 QGIS 图层返回，可保存为 GeoJSON
- 运行前按面积与影像实时显示 credits 价格

## 适用场景

- 为城市地图更新提取单个新城区的建筑物
- 将无人机勘测的 GeoTIFF 直接上传并提取要素
- 检索最新卫星影像并对特定区域跑提取任务
- 在 QGIS 内查看、编辑并导出历史处理结果

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L4: Mapflow by Geoalert runs AI models on the imagery you
> L13: - **Start from a scenario.** Pick a ready-made task (map every building, forest and tree cover, roads,
> L30: 1. **Install.** In QGIS, open Plugins › Manage and Install Plugins…, search for **Mapflow Next** and install

## 星数曲线

```mermaid
xychart-beta
    title "Geoalert/mapflow-qgis 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-10 35 → 2026-12-09 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a231cce83d33` · [字段定义](../../DATASET.md)*
