# obss/sahi

⭐ 5,672 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/obss/sahi) · [官网](https://obss.github.io/sahi/) · 组织维护

**面向大图小目标检测的切片推理视觉库**

SAHI 是一个视觉推理库，针对大尺寸图像（无人机航拍、卫星瓦片、4K 帧）中小目标易漏检的问题，将图像切成重叠切片分别推理后合并为整图预测，无需重训练模型。库本身与框架无关，通过统一的 AutoDetectionModel 接口支持 Ultralytics、HuggingFace、Roboflow、MMDetection、Detectron2、TorchVision 等检测框架，切换只需改一个 model_type 参数。提供 Python API 与 CLI（sahi predict/coco 系列命令），附带 COCO 数据集切片/合并/转换/评估工具、按目标尺寸的错误分析图表，以及 FiftyOne 集成与视频推理、批量切片推理、GPU 加速后处理。以 pip/conda 包发布，有 ICIP 2022 论文与多语言文档。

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

- 切片推理（sliced inference）与跨切片合并策略（GREEDYNMM、NMM、NMS、LSNMS、STITCH）
- 统一 API 接入 Ultralytics、HuggingFace、Roboflow、MMDetection、Detectron2、TorchVision 等框架
- CCO 工具集：数据集切片/合并/过滤/格式转换、逐类 AP/AR 评估、错误分析图表导出
- CLI 命令行预测、FiftyOne 集成、视频推理与批量 GPU 加速后处理

## 适用场景

- 对无人机航拍或卫星影像做小目标检测
- 4K 视频帧中检测微小目标而无需重训模型
- 在多个检测框架间切换做基准对比
- 对 COCO 格式数据集做切片、评估与错误分析

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L6: A lightweight vision library for large scale object detection and instance segmentation,
> L46: retraining**: it cuts the image into overlapping slices, runs your model on each one, and merges the results
> L54:  Swap between YOLO26, RT-DETR, RF-DETR, GroundingDINO, MMDetection, Detectron2, TorchVision and more by

## 星数曲线

```mermaid
xychart-beta
    title "obss/sahi 星数(近 22 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 5614 --> 5677
    line [5619, 5620, 5625, 5628, 5630, 5632, 5635, 5638, 5642, 5643, 5644, 5648, 5649, 5656, 5657, 5656, 5658, 5659, 5661, 5663, 5666, 5672]
```

2026-12-01 5,619 → 2026-12-31 5,672（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4d018e136e91` · [字段定义](../../DATASET.md)*
