# obss/sahi

⭐ 5,663 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/obss/sahi) · [官网](https://obss.github.io/sahi/) · 组织维护 · 中文 README

**面向 CV 开发者的大图小目标切片推理库**

一个用于大尺度目标检测与实例分割的视觉库：无需重训练模型，将大图（航拍、卫星、4K 帧）切成重叠切片分别推理，再通过 GREEDYNMM/NMM/NMS/LSNMS 等合并策略输出全图预测。提供统一 API 与 CLI（sahi predict、sahi coco 系列工具），支持 Ultralytics、HuggingFace、MMDetection、Detectron2、TorchVision 等框架，附带 COCO 数据集切片/转换/评估、错误分析绘图、FiftyOne 集成与视频推理。以 pip 包分发，有 ICIP 2022 论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 切片推理自动确定切片尺寸并跨切片边界合并结果
- 统一 AutoDetectionModel API，改一个 model_type 即可切换多框架
- COCO 工具链：切片、合并、格式转换、classwise AP/AR 评估、错误分析图
- 批量切片推理、GPU 加速后处理、视频支持与 FiftyOne 集成

## 适用场景

- 无人机或卫星影像中检测小目标
- 4K 视频流的目标检测与实例分割
- 评估与对比检测模型在不同尺寸目标上的错误
- COCO 数据集切片、转 YOLO 格式等预处理

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L6: A lightweight vision library for large scale object detection and instance segmentation,
> L44: Object detectors are trained on images a few hundred pixels wide. Feed them a drone shot, a satellite tile or
> L46: retraining**: it cuts the image into overlapping slices, runs your model on each one, and merges the results

## 星数曲线

```mermaid
xychart-beta
    title "obss/sahi 星数(近 20 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 5615 --> 5667
    line [5619, 5620, 5625, 5628, 5630, 5632, 5635, 5638, 5642, 5643, 5644, 5648, 5649, 5656, 5657, 5656, 5658, 5659, 5661, 5663]
```

2026-11-28 5,619 → 2026-12-27 5,663（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `cf8efc1478c7` · [字段定义](../../DATASET.md)*
