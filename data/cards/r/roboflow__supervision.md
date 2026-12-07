# roboflow/supervision

⭐ 51,953 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/roboflow/supervision) · [官网](https://supervision.roboflow.com) · 组织维护

**给计算机视觉开发者的可复用工具库：标注、检测处理与数据集管理**

Roboflow 维护的 Python 计算机视觉工具库，提供模型无关的检测结果处理接口、可定制的结果标注可视化工具，以及 YOLO/COCO 等格式数据集的加载、切分、合并、转换与保存功能。通过连接器接入 Ultralytics、Transformers、MMDetection、Inference 等库的模型，配合检测、跟踪与区域计数等模块构建视觉应用。要求 Python>=3.10，通过 pip 安装，部分模型连接器需安装可选依赖（如 Roboflow API key）。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.1 天,年发版 17,210 位贡献者
- 涨星:近 1 天 **+8**(自 20261016 起算)
- 安装:pypi 包 `supervision` 月下载 839,145

## 能力要点

- 模型无关设计，提供 Ultralytics/Transformers/MMDetection/Inference 等连接器
- 高度可定制的检测结果标注可视化工具集
- 支持 YOLO 等格式数据集的加载、切分、合并、转换与保存
- 提供教程覆盖区域驻留时间分析、车速估计与多目标跟踪

## 适用场景

- 把不同框架的检测模型结果统一成 sv.Detections 处理
- 给检测结果画框、画分割掩码做可视化
- 在 YOLO/COCO 格式间转换并切分检测数据集
- 做区域计数、驻留时间或车速估计类视频分析

## 场景标签

`目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L22: **We are your essential toolkit for computer vision.** From data loading to real-time zone counting, we provide the
> L38: Supervision was designed to be model agnostic. Just plug in any classification, detection, or segmentation model. F

## 星数曲线

```mermaid
xychart-beta
    title "roboflow/supervision 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 51279 --> 52014
    line [51340, 51552, 51583, 51597, 51602, 51610, 51625, 51633, 51641, 51659, 51671, 51676, 51677, 51689, 51699, 51706, 51724, 51735, 51742, 51746, 51759, 51775, 51788, 51838, 51926, 51953]
```

2026-11-07 51,340 → 2026-12-07 51,953（+613）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `576a1ea2c5d4` · [字段定义](../../DATASET.md)*
