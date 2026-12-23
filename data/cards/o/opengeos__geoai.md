# opengeos/geoai

⭐ 3,555 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/opengeos/geoai) · [官网](https://opengeoai.org) · 个人维护

**给地理空间研究者用深度学习处理遥感与矢量数据的 Python 包**

将 PyTorch、Transformers、PyTorch Segmentation Models、torchange 等框架与地理空间数据处理整合的 Python 包，覆盖数据检索下载、训练集自动制备（切片与标签生成）、分类/检测/分割模型训练、对新数据的推理管线，以及基于 Leafmap/MapLibre 的可视化和 QGIS 插件。支持 GeoTIFF、GeoJSON 等多种格式，含 GPU 可用时自动设备管理、CLI、MCP Server 与 AI Agent 模块，提供 50+ 模块与大量 notebook 示例，MIT 许可。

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

- 六类核心能力：数据下载、数据集制备、训练、推理、可视化、QGIS 无代码工作流
- 遥感基础模型适配器（DINOv3、Prithvi、TerraTorch 等）与 LoRA 微调
- PyTorch-to-ONNX 导出、流式分块推理、k-fold 空间交叉验证
- CLI、YAML/JSON 批处理管线、MCP Server 与自然语言 GeoAI Agent

## 适用场景

- 从卫星影像提取建筑物轮廓、水体、光伏板等地物
- 训练土地覆盖分类与变化检测模型并部署到新区域
- 教学场景中用 notebook 示例演示地理空间深度学习流程

## 场景标签

`目标检测` `微调` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L19: GeoAI is a comprehensive Python package designed to bridge artificial intelligence (AI) and geospatial data analysi
> L25: 3. Model training for tasks such as classification, detection, and segmentation.
> L26: 4. Inference pipelines for applying models to new geospatial datasets.

## 星数曲线

```mermaid
xychart-beta
    title "opengeos/geoai 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3474 --> 3562
    line [3481, 3488, 3494, 3499, 3498, 3502, 3506, 3510, 3512, 3514, 3516, 3518, 3525, 3529, 3530, 3534, 3537, 3539, 3543, 3546, 3548, 3549, 3552, 3555]
```

2026-11-24 3,481 → 2026-12-23 3,555（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c798257b1878` · [字段定义](../../DATASET.md)*
