# matlab-deep-learning/Pretrained-YOLOv8-Network-For-Object-Detection

⭐ 70 · MATLAB · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/matlab-deep-learning/Pretrained-YOLOv8-Network-For-Object-Detection) · [官网](https://in.mathworks.com/help/vision/ug/getting-started-with-object-detection-using-deep-learning.html) · 组织维护

**为 MATLAB 用户提供 YOLOv8 预训练模型的目标检测与实例分割**

MathWorks 维护的仓库，提供在 COCO 2017 上训练的 5 种规模（n/s/m/l/x）YOLOv8 预训练网络，可在 MATLAB 中执行 80 类目标检测与实例分割；支持在自定义数据集上迁移学习训练检测器，训练需 GPU 驱动且 Windows 上需 Visual Studio C++ 编译器；支持经 MATLAB Coder/GPU Coder/Deep Learning HDL Toolbox 生成代码部署到嵌入式平台与 FPGA，并提供 Simulink 模型。需 MATLAB R2024a 及以上与多个工具箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 yolov8n/s/m/l/x 五种预训练权重，COCO 80 类检测与实例分割
- installUltralytics.m 自动搭建 Python 环境用于训练
- 支持 MATLAB Coder、GPU Coder、FPGA（ZCU102）代码生成部署
- R2026a 起可用 Object Detector Analyzer 可视化与评估检测结果

## 适用场景

- 在 MATLAB 中对图像做目标检测
- 用自定义数据集微调 YOLOv8 检测器
- 将检测模型部署到 GPU/嵌入式/FPGA 平台
- 在 Simulink 中集成检测流程仿真

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L3: This repository offers a variety of pretrained YOLO v8[1] networks for object detection and instance segmentation in

## 星数曲线

```mermaid
xychart-beta
    title "matlab-deep-learning/Pretrained-YOLOv8-Network-For-Object-Detection 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 69 --> 71
    line [70, 70]
```

2026-12-03 70 → 2027-01-02 70（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `250fcea3cb6b` · [字段定义](../../DATASET.md)*
