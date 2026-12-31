# obss/sahi

⭐ 5,672 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/obss/sahi) · [官网](https://obss.github.io/sahi/) · 组织维护 · 中文 README

**给检测模型做切片推理的视觉库：大图小目标不漏检**

SAHI 提供切片辅助超推理：将大图切为重叠切片，在各切片上运行已有检测模型，再按 GREEDYNMM/NMM/NMS/LSNMS 等策略合并回全图预测，无需重新训练。通过统一的 AutoDetectionModel API 接入 Ultralytics、HuggingFace、Roboflow、MMDetection、Detectron2、TorchVision 等框架，切换仅需修改 model_type 参数。附带 COCO 数据集切片/合并/转换/评估工具、错误分析图表与 CLI（sahi predict/coco 命令），支持批量推理、GPU 加速后处理、视频与 FiftyOne 集成。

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

- 切片推理+多策略跨片合并，无需重训提升小目标检出
- 统一 API 接入多个检测框架，改 model_type 即可切换
- COCO 工具链：切片、合并、AP/AR 评估、错误分析图导出
- CLI 支持图像/视频预测及 FiftyOne 结果浏览

## 适用场景

- 对无人机/卫星影像做小目标检测
- 4K 大图中运行已有检测模型且不漏检
- 评估对比多个检测模型在 COCO 数据上的误检表现
- 将 COCO 标注数据转换为 YOLO 格式

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L6: A lightweight vision library for large scale object detection and instance segmentation,
> L46: retraining**: it cuts the image into overlapping slices, runs your model on each one, and merges the results
> L141: Every framework uses the same `AutoDetectionModel.from_pretrained()` call, only `model_type` changes.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6b8b8fe81f54` · [字段定义](../../DATASET.md)*
