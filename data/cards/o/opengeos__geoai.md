# opengeos/geoai

⭐ 3,548 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/opengeos/geoai) · [官网](https://opengeoai.org) · 个人维护

**给地理空间研究者提供 AI 遥感分析的一站式 Python 包**

GeoAI 是连接人工智能与地理空间数据分析的 Python 包，覆盖遥感影像检索下载、训练数据自动制备（影像切片与标签生成）、分类/检测/分割模型训练、推理管线和交互式可视化六个环节，并提供 QGIS 插件实现无代码工作流。内置 PyTorch Segmentation Models、遥感基础模型适配器（DINOv3、Prithvi 等）、ONNX 导出、CLI、批处理管线与 AI Agent/MCP Server。支持 GeoTIFF、GeoJSON 等多格式，GPU 可用时自动启用；conda-forge 与 PyPI 双渠道分发，另配套书籍与视频教程。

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

- 六位一体流程：数据下载→数据集制备→训练→推理→可视化→QGIS 集成
- 遥感基础模型目录与统一适配器，支持 LoRA 微调与嵌入索引
- 支持 ONNX 导出、流式大影像推理、空间交叉验证防泄漏
- 含 CLI、YAML 批处理管线、AI Agent 与 MCP Server

## 适用场景

- 从卫星影像提取建筑物足迹或太阳能板
- 土地覆盖分类与多时相变化检测
- 为遥感深度学习准备无泄漏的训练数据集
- 在 QGIS 桌面端零代码运行 AI 分析

## 场景标签

`目标检测` `微调` `模型训练` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L19: GeoAI is a comprehensive Python package designed to bridge artificial intelligence (AI) and geospatial data analysi
> L25: 3. Model training for tasks such as classification, detection, and segmentation.
> L78: - Specialized segmentation algorithms optimized for satellite and aerial imagery (buildings, water bodies, wetlands

## 星数曲线

```mermaid
xychart-beta
    title "opengeos/geoai 星数(近 23 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3473 --> 3554
    line [3480, 3479, 3481, 3488, 3494, 3499, 3498, 3502, 3506, 3510, 3512, 3514, 3516, 3518, 3525, 3529, 3530, 3534, 3537, 3539, 3543, 3546, 3548]
```

2026-11-20 3,480 → 2026-12-19 3,548（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `aea3c1fd3f7c` · [字段定义](../../DATASET.md)*
