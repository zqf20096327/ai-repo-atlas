# opengeos/geoai

⭐ 3,498 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/opengeos/geoai) · [官网](https://opengeoai.org) · 个人维护

**将深度学习应用于地理空间数据分析的 Python 包**

连接 AI 与地理空间数据分析的 Python 包，覆盖遥感影像与矢量数据的检索下载、训练数据制备（影像切片与标签生成）、分类/检测/分割模型的训练与推理、交互式可视化及 QGIS 插件集成，底层整合 PyTorch、Transformers、Segmentation Models 与 torchange 等框架。支持 GeoTIFF、GeoJSON、GeoPackage 等多种格式，含 50+ 模块、CLI、批量流水线、AI Agents 与 MCP Server。提供 pip/conda/mamba/uv 安装，GPU 可用时自动管理设备。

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

- 覆盖数据检索、数据集制备、模型训练、推理、可视化的六项核心能力
- 整合 PyTorch/Transformers/Segmentation Models 等框架，GPU 自动设备管理
- 提供 QGIS 插件，可在桌面环境无代码运行 AI 地理工作流
- 提供 AI Agents 与 MCP Server 以接入 LLM 客户端与编程 agent

## 适用场景

- 从卫星/航空影像提取建筑物轮廓、水体、光伏板等目标
- 土地覆盖分类与多时相变化检测
- 地理空间 AI 研究与教学中的可复现示例工作流

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L19: GeoAI is a comprehensive Python package designed to bridge artificial intelligence (AI) and geospatial data analysi
> L25: 3. Model training for tasks such as classification, detection, and segmentation.

## 星数曲线

```mermaid
xychart-beta
    title "opengeos/geoai 星数(近 21 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 3432 --> 3505
    line [3443, 3445, 3446, 3447, 3449, 3450, 3438, 3461, 3463, 3466, 3470, 3473, 3474, 3477, 3480, 3479, 3481, 3488, 3494, 3499, 3498]
```

2026-10-27 3,443 → 2026-11-29 3,498（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `bf61caa5c089` · [字段定义](../../DATASET.md)*
