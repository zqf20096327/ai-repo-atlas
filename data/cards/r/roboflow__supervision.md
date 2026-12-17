# roboflow/supervision

⭐ 52,057 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/roboflow/supervision) · [官网](https://supervision.roboflow.com) · 组织维护

**给 CV 开发者提供检测后处理的 Python 工具集**

Supervision 是一个开源 Python 工具包，用于在已有视觉模型之上构建应用：各框架的预测结果统一转换为 sv.Detections 对象，提供图像/视频标注器（20 余种）、区域与越线计数、小目标切片、YOLO/COCO/Pascal VOC 数据集转换以及 mAP/混淆矩阵等评估指标。核心包不依赖深度学习框架，仅需 NumPy、SciPy、Pillow、Matplotlib、PyAV 等依赖，Python>=3.10，MIT 许可。模型本体由外部框架提供，工具包自身不做推理。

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

- 多框架预测结果统一转换为 sv.Detections 对象
- 20 余个可组合的图像/视频标注器
- LineZone/PolygonZone 计数、跟踪与驻留时间工具
- mAP、precision、recall、F1、混淆矩阵等模型评估指标

## 适用场景

- 把不同检测框架的输出统一接入同一套后处理流程
- 在视频里做越线计数、区域驻留和热力图可视化
- 在 YOLO、COCO、Pascal VOC 数据集格式之间转换
- 对检测模型跑 mAP 与混淆矩阵评估

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L18: **Supervision is the open-source Python toolkit for building computer vision applications around your model.** Brin
> L57: Supervision is model agnostic. Connectors turn the output of Roboflow Inference, Ultralytics, Transformers, SAM, De

## 星数曲线

```mermaid
xychart-beta
    title "roboflow/supervision 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 51620 --> 52096
    line [51659, 51671, 51676, 51677, 51689, 51699, 51706, 51724, 51735, 51742, 51746, 51759, 51775, 51788, 51838, 51926, 51953, 51968, 51983, 52001, 52028, 52040, 52042, 52051, 52057]
```

2026-11-18 51,659 → 2026-12-17 52,057（+398）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9269921c2fbe` · [字段定义](../../DATASET.md)*
