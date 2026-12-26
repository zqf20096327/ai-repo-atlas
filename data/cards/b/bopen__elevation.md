# bopen/elevation

⭐ 357 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/bopen/elevation) · [官网](http://elevation.bopen.eu) · 组织维护

**为 GIS/遥感用户下载、缓存并裁剪全球数字高程模型数据**

elevation 是 B-Open 赞助维护的开源命令行工具与 Python 库，提供 Mapzen Terrain Tiles、Copernicus DEM GLO-30/GLO-90、ALOS World 3D、SRTM 30m/90m、GEDTM30 等全球 DEM 数据集的下载、缓存与按地理范围裁剪。通过 `eio` 命令行或 `elevation` 模块 API 使用；GLO 与 GEDTM30 产品以云端存储原地读取、分块缓存；支持按另一 GIS 数据源范围裁剪，并提供缓存管理与 STAC 元数据查看子命令。依赖 GDAL 命令行工具，提供 selfcheck 自检命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口下载并裁剪 8 个全球 DEM 数据集（MAPZEN/GLO-30/GLO-90/AW3D30/SRTM1/SRTM3/GEDTM30）
- 首次下载后本地缓存 GeoTIFF，后续访问同一及邻近区域更快
- --reference 选项可按任意 GDAL/OGR 支持的栅格或矢量数据范围裁剪 DEM
- 提供 eio 命令行与 Python API 两套用法，及 selfcheck 自检

## 适用场景

- 为指定地理范围下载裁剪 DEM 栅格用于地形分析
- 为遥感/机器学习项目批量准备高程输入数据
- 按已有影像或矢量边界裁剪对应区域高程

## 场景标签

 · 领域:地理空间/遥感数据工具

## 证据(README 行号)

> L8: Elevation provides easy download, cache and access of the global datasets:
> L70: Note that *elevation* v2.0 requires Python 3.11 or later.
> L222: ## Python API

## 星数曲线

```mermaid
xychart-beta
    title "bopen/elevation 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-12", "2026-12-18", "2026-12-26"]
    y-axis "stars" 354 --> 358
    line [356, 355, 356, 357, 357]
```

2026-11-27 356 → 2026-12-26 357（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `937eda4086f2` · [字段定义](../../DATASET.md)*
