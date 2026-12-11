# roboflow/supervision

⭐ 51,983 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/roboflow/supervision) · [官网](https://supervision.roboflow.com) · 组织维护

**给 CV 开发者的可复用工具库：检测处理、标注与数据集工具**

Roboflow 维护的计算机视觉工具库，定位为模型无关（model agnostic）：可接入任意分类、检测或分割模型，并为 Ultralytics、Transformers、MMDetection、Inference 等库提供连接器，rfdetr 等集成可直接返回 sv.Detections。功能覆盖检测结果标注（annotators）、区域计数、数据集加载/拆分/合并/保存/格式转换（支持 YOLO、COCO 等格式）以及教程资源。需 Python>=3.10，pip 安装，部分示例需安装可选依赖。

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

- 模型无关设计，为 Ultralytics/Transformers/MMDetection/Inference 提供连接器
- 可定制标注器（annotators）用于检测结果可视化
- 数据集工具：加载、拆分、合并、保存、格式转换（YOLO/COCO）
- 提供教程、how-to 指南与 cookbook 资源

## 适用场景

- 把不同框架的检测模型结果统一成 sv.Detections 做后处理
- 给检测/分割结果绘制可视化标注
- 在 YOLO、COCO 等格式间转换与拆分合并检测数据集
- 学习目标检测、多目标跟踪、速度估计等端到端案例

## 场景标签

`目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L22: **We are your essential toolkit for computer vision.** From data loading to real-time zone counting, we provide the
> L38: Supervision was designed to be model agnostic. Just plug in any classification, detection, or segmentation model. F

## 星数曲线

```mermaid
xychart-beta
    title "roboflow/supervision 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 51564 --> 52021
    line [51602, 51610, 51625, 51633, 51641, 51659, 51671, 51676, 51677, 51689, 51699, 51706, 51724, 51735, 51742, 51746, 51759, 51775, 51788, 51838, 51926, 51953, 51968, 51983, 51983]
```

2026-11-12 51,602 → 2026-12-11 51,983（+381）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e2c19b78f86a` · [字段定义](../../DATASET.md)*
