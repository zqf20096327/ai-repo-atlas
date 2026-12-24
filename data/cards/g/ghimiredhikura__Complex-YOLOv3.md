# ghimiredhikura/Complex-YOLOv3

⭐ 200 · Python · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/ghimiredhikura/Complex-YOLOv3) · 个人维护

**给研究者用 PyTorch 复现 Complex-YOLO 做 3D 点云目标检测**

Complex-YOLO 的非官方 PyTorch 实现：以 YOLOv3 为骨干、结合 LiDAR 点云的鸟瞰图表示，对 KITTI 格式数据做实时 3D 目标检测（Car/Pedestrian/Cyclist）。README 给出自带 KITTI 样例的检测演示脚本、训练与 mAP 评估命令、两套模型配置及对应预训练 checkpoint 下载。环境准备与 KITTI 数据集组织需按仓库内 SETUP.md 操作，模型与数据准备分属不同步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YOLOv3 + 鸟瞰图 LiDAR 表示的 3D 目标检测实现
- 提供 Complex-YOLOv3 与 Complex-Tiny-YOLOv3 两套配置及预训练 checkpoint
- 内置小型 KITTI 样例数据可直接运行检测演示
- 提供训练、检测、mAP 评估脚本

## 适用场景

- 在 KITTI 点云数据上训练并评估 3D 目标检测模型
- 用自带样例跑通 LiDAR 检测演示并查看可视化结果
- 以该实现为基础做 3D 检测相关研究实验

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: Unofficial PyTorch implementation of Complex-YOLO: Real-time 3D Object Detection on Point Clouds, using YOLOv3 and b
> L9: AP (%) on the repository's 1,481-image KITTI validation split, using the original custom evaluator at IoU 0.5.

## 星数曲线

```mermaid
xychart-beta
    title "ghimiredhikura/Complex-YOLOv3 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 199 --> 201
    line [200, 200]
```

2026-12-21 200 → 2026-12-24 200（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5df572da21a0` · [字段定义](../../DATASET.md)*
