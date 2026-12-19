# obss/sahi

⭐ 5,656 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/obss/sahi) · [官网](https://obss.github.io/sahi/) · 组织维护

**面向开发者的切片推理库：检测大图中的小目标**

SAHI（Slicing Aided Hyper Inference）提供切片辅助推理流程：将大尺寸图像切成重叠切片，分别运行已有检测模型，再通过 GREEDYNMM/NMM/NMS/LSNMS 等合并算法生成整图预测，无需重新训练模型。提供统一 API 接入 Ultralytics、HuggingFace、Roboflow、MMDetection、Detectron2、TorchVision 等框架，附带 COCO 数据集切片/合并/转换/评估工具、CLI 命令、FiftyOne 集成与错误分析图表。以 pip 包形式分发，支持批处理推理、GPU 加速后处理与视频输入。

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
- 统一 AutoDetectionModel API，通过 model_type 切换多个检测框架
- COCO 工具集：切片、合并、拆分、过滤、格式转换与逐类 AP/AR 评估
- CLI 工具 sahi predict/analyse/fiftyone 及错误分析图表导出

## 适用场景

- 对无人机航拍、卫星影像等大图做小目标检测
- 在 COCO 数据集上评估和对比多个检测结果并生成错误分析图
- 将 COCO 标注转换为 Ultralytics YOLO 格式
- 在 FiftyOne 中按误检排序浏览预测结果

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L6: A lightweight vision library for large scale object detection and instance segmentation,
> L44: retraining**: it cuts the image into overlapping slices, runs your model on each one, and merges the results
> L55:  📊 COCO toolkit

## 星数曲线

```mermaid
xychart-beta
    title "obss/sahi 星数(近 19 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 5604 --> 5660
    line [5608, 5609, 5611, 5615, 5619, 5620, 5625, 5628, 5630, 5632, 5635, 5638, 5642, 5643, 5644, 5648, 5649, 5656, 5656]
```

2026-11-20 5,608 → 2026-12-19 5,656（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `b799ecd32d1c` · [字段定义](../../DATASET.md)*
