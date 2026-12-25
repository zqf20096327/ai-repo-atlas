# aarcosg/traffic-sign-detection

⭐ 334 · Jupyter Notebook · MIT · 推送 2026-12-14 · [GitHub](https://github.com/aarcosg/traffic-sign-detection) · [官网](https://doi.org/10.1016/j.neucom.2018.08.009) · 个人维护

**交通标志检测的论文代码：多模型对比与预训练模型**

论文 'Evaluation of deep neural networks for traffic sign detection systems' 的配套代码。在 GTSDB 数据集上用迁移学习微调 Faster R-CNN、R-FCN、SSD、YOLO V2 四类检测器与多种特征提取器，提供预训练模型下载、GTSDB TFRecords 生成脚本、测试/训练/评估指令与 Jupyter Notebook，并报告 mAP、内存、运行时间、FLOPs 等指标。基于 TensorFlow 1.x，依赖 TensorFlow Object Detection API 与 darkflow，复现需 TF 1.15 + Python 3.7 环境。面向目标检测研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 8 个在 GTSDB 上微调的预训练模型（Faster R-CNN/R-FCN/SSD/YOLO V2）
- 报告 mAP、参数量、FLOPs、内存与执行时间等对比指标
- 提供 GTSDB TFRecords 生成脚本与训练配置文件
- 提供在新图像上运行与评估的 Jupyter Notebook

## 适用场景

- 复现交通标志检测论文的实验结果
- 在 GTSDB 数据集上训练或微调目标检测模型
- 用自己的图像测试预训练交通标志检测模型

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L6: This is the code for the paper
> L14: The paper addresses the problem of traffic sign detection analysing the state-of-the-art of several object-detectio

## 星数曲线

```mermaid
xychart-beta
    title "aarcosg/traffic-sign-detection 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-25"]
    y-axis "stars" 333 --> 335
    line [334, 334]
```

2026-12-16 334 → 2026-12-25 334（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `6c505c57d88d` · [字段定义](../../DATASET.md)*
