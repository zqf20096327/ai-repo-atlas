# roboflow/supervision

⭐ 52,190 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/roboflow/supervision) · [官网](https://supervision.roboflow.com) · 组织维护

**计算机视觉应用的模型后处理工具库：检测、标注、计数、评测**

围绕已有视觉模型构建应用的 Python 工具包：各框架（RF-DETR、Ultralytics、Transformers、SAM 等）的预测输出统一转换为 sv.Detections 对象，在此之上提供图像/视频标注器（20 余种）、区域与越线计数、小目标切片、数据集格式转换（YOLO/COCO/Pascal VOC）以及 mAP、混淆矩阵等评测指标。核心包不依赖深度学习框架，仅需 NumPy、SciPy、Pillow 等轻量依赖，Python>=3.10，MIT 许可，由 Roboflow 维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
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

- 多框架预测输出统一转换为 sv.Detections 对象
- 20 余种可组合标注器（框、掩码、轨迹、热图、模糊等）
- LineZone/PolygonZone 计数、驻留时间与 InferenceSlicer 小目标切片
- YOLO/COCO/Pascal VOC 数据集加载、合并与互转及 mAP/混淆矩阵评测

## 适用场景

- 把不同检测模型接入同一套标注、计数与过滤流水线
- 对高分辨率图像做小目标切片检测
- 在 YOLO、COCO、Pascal VOC 格式间转换数据集
- 评测和对比检测模型的 mAP、召回与混淆矩阵

## 场景标签

`目标检测` `图像视频处理` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: **Supervision is the open-source Python toolkit for building computer vision applications around your model.** Brin
> L24: - **Works with your model.** Keep the detector you already use: RF-DETR, Ultralytics, Transformers, SAM, Roboflow I
> L57: Supervision is model agnostic. Connectors turn the output of Roboflow Inference, Ultralytics, Transformers, SAM, De

## 星数曲线

```mermaid
xychart-beta
    title "roboflow/supervision 星数(近 25 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 51639 --> 52240
    line [51689, 51699, 51706, 51724, 51735, 51742, 51746, 51759, 51775, 51788, 51838, 51926, 51953, 51968, 51983, 52001, 52028, 52040, 52042, 52051, 52057, 52075, 52123, 52166, 52190]
```

2026-11-22 51,689 → 2026-12-21 52,190（+501）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b0d1a8de0a7d` · [字段定义](../../DATASET.md)*
