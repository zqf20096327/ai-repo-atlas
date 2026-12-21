# phd-benel/yolov8_gold

⭐ 24 · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/phd-benel/yolov8_gold) · [官网](https://link.springer.com/chapter/10.1007/978-3-031-54318-0_27) · 个人维护 · 中文 README

**面向电力巡检的绝缘子破损检测模型与数据集**

研究型仓库：将 Gold-YOLO 的颈部网络（Gather-and-Distribute 特征融合机制）替换进 YOLOv8，用于无人机航拍图像中玻璃绝缘子破损缺陷的检测。提供模型配置 YAML、预训练权重（YOLOv8-Gold-M）、自建的 VPMBGI 数据集（1,010 张越南航拍图及标注）、Google Colab 训练复现笔记本，并链接论文（Springer 出版，AGPL-3.0 许可）。未提供独立安装命令与部署说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 VPMBGI 数据集：1,010 张带标注的越南航拍图像
- 提供 YOLOv8-Gold-M 预训练权重下载
- 提供 Google Colab 笔记本用于训练与实验复现
- 用 Gold-YOLO 颈部替换 YOLOv8 Neck 的改进架构

## 适用场景

- 无人机输电线路巡检中自动检测玻璃绝缘子破损
- 复现论文中的小目标缺陷检测实验
- 基于 VPMBGI 数据集开展电力设备缺陷检测研究

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: **An improved YOLOv8-based object detection model for automated detection of broken glass insulators in UAV-based po
> L23: **YOLOv8-Gold** addresses these challenges by integrating the neck architecture of Gold-YOLO into the YOLOv8 detect
> L89: The pretrained YOLOv8-Gold-M model, trained on the VPMBGI dataset, is available here:

## 星数曲线

```mermaid
xychart-beta
    title "phd-benel/yolov8_gold 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-18 24 → 2026-12-21 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `06ddb2db6477` · [字段定义](../../DATASET.md)*
