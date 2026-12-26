# opengeos/geoai

⭐ 3,566 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/opengeos/geoai) · [官网](https://opengeoai.org) · 个人维护

**面向地理空间研究者的 AI 遥感分析 Python 包**

GeoAI 是一个连接 AI 与地理空间数据分析的 Python 包，提供处理卫星影像、航拍与矢量数据的统一框架，集成 PyTorch、Transformers、PyTorch Segmentation Models 与 torchange 等库。核心能力覆盖遥感数据检索下载、训练集自动制备（影像切片与标签）、分类/检测/分割模型训练与推理、Leafmap/MapLibre 可视化，并通过专属插件支持在 QGIS 桌面环境中免代码运行 AI 地理工作流。支持 GeoTIFF 等多种数据格式，GPU 可用时自动管理设备；安装方式包括 pip、conda、mamba 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六项核心能力：数据检索下载、数据集制备、模型训练、推理、可视化、QGIS 插件
- 支持 GeoTIFF/JPEG2000/GeoJSON/Shapefile/GeoPackage 多格式，GPU 自动设备管理
- 集成遥感基础模型目录与适配器（DINOv3、Prithvi 等），支持 LoRA 微调
- 提供 CLI、AI Agents 工作流与 MCP Server

## 适用场景

- 从卫星影像提取建筑物足迹或分类土地覆盖
- 训练自己的遥感分割模型并批量推理
- 在 QGIS 中免代码运行 AI 地理分析流程
- SAR 洪水范围制图与变化检测

## 场景标签

`目标检测` `模型训练` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L19: GeoAI is a comprehensive Python package designed to bridge artificial intelligence (AI) and geospatial data analysi
> L25: 3. Model training for tasks such as classification, detection, and segmentation.
> L26: 4. Inference pipelines for applying models to new geospatial datasets.

## 星数曲线

```mermaid
xychart-beta
    title "opengeos/geoai 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3487 --> 3573
    line [3494, 3499, 3498, 3502, 3506, 3510, 3512, 3514, 3516, 3518, 3525, 3529, 3530, 3534, 3537, 3539, 3543, 3546, 3548, 3549, 3552, 3555, 3562, 3564, 3566]
```

2026-11-27 3,494 → 2026-12-26 3,566（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `caa51619caeb` · [字段定义](../../DATASET.md)*
