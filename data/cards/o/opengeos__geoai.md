# opengeos/geoai

⭐ 3,502 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/opengeos/geoai) · [官网](https://opengeoai.org) · 个人维护

**面向遥感/地理研究者，提供地理空间 AI 分析与训练的 Python 包**

Python 包，将深度学习工作流与地理空间数据处理整合：支持影像检索下载（STAC）、训练数据集自动生成、分类/检测/分割模型训练、推理管线及交互式可视化，并集成 PyTorch、Transformers、Segmentation Models 等框架。提供 50 余个模块与大量 notebook 示例，支持 GeoTIFF 等多格式与 GPU 自动管理，另有 QGIS 插件实现无代码操作。安装需 pip/conda；GPU/CUDA 配置见安装指南。目标用户为地理研究者、AI 从业者与教学者。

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

- 六项核心能力：数据下载、数据集制备、模型训练、推理、可视化、QGIS 集成
- 支持多种遥感基础模型适配器（DINOv3、Prithvi 等）及 LoRA 微调
- 提供 CLI（geoai doctor/raster/segment 等）与批量处理管线（YAML/JSON 配置）
- 内置 AI Agents 与 MCP Server 用于自然语言地理空间工作流

## 适用场景

- 从卫星影像提取建筑物轮廓或进行土地覆盖分类
- 为遥感深度学习任务自动生成带标签的训练数据
- 在 QGIS 中无代码运行地理空间 AI 工作流
- 教学场景中使用可复现的 notebook 示例

## 场景标签

`目标检测` `微调` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L19: GeoAI is a comprehensive Python package designed to bridge artificial intelligence (AI) and geospatial data analysi
> L25: 3. Model training for tasks such as classification, detection, and segmentation.
> L30: GeoAI addresses the growing demand for accessible AI tools in geospatial research by providing high-level APIs that

## 星数曲线

```mermaid
xychart-beta
    title "opengeos/geoai 星数(近 21 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 3432 --> 3508
    line [3446, 3447, 3449, 3450, 3438, 3461, 3463, 3466, 3470, 3473, 3474, 3477, 3480, 3479, 3481, 3488, 3494, 3499, 3498, 3502, 3502]
```

2026-10-29 3,446 → 2026-12-01 3,502（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `913474c38f9a` · [字段定义](../../DATASET.md)*
