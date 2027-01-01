# roboflow/supervision

⭐ 52,385 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/roboflow/supervision) · [官网](https://supervision.roboflow.com) · 组织维护

**为 CV 开发者提供的模型预测后处理工具库**

开源 Python 工具集，围绕用户自选的检测/分割模型构建应用：将各框架输出统一转换为 `sv.Detections` 对象，提供图像与视频标注器（20 余种）、区域与线计数、小目标切片、数据集格式转换（YOLO/COCO/Pascal VOC）及 mAP、precision、recall、F1、混淆矩阵等评估指标。核心包不依赖深度学习框架，仅依赖 NumPy、SciPy、Pillow、Matplotlib、PyAV 等轻量库；MIT 许可，Python>=3.10。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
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

- 多框架连接器将模型输出统一为 sv.Detections
- 20 余种可组合的图像/视频标注器
- YOLO/COCO/Pascal VOC 数据集加载、拆分、合并与转换
- 内置 mAP/mAR/precision/recall/F1/混淆矩阵评估指标

## 适用场景

- 在不重写管线的情况下切换不同检测模型
- 给检测结果绘制框、掩码、轨迹、热力图等可视化
- 统计区域进出人数与越线计数
- 在 YOLO、COCO、Pascal VOC 间转换数据集

## 场景标签

`图像视频处理` `目标检测` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: **Supervision is the open-source Python toolkit for building computer vision applications around your model.** Brin
> L24: - **Works with your model.** Keep the detector you already use: RF-DETR, Ultralytics, Transformers, SAM, Roboflow I
> L57: Supervision is model agnostic. Connectors turn the output of Roboflow Inference, Ultralytics, Transformers, SAM, De

## 星数曲线

```mermaid
xychart-beta
    title "roboflow/supervision 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 51697 --> 52447
    line [51759, 51775, 51788, 51838, 51926, 51953, 51968, 51983, 52001, 52028, 52040, 52042, 52051, 52057, 52075, 52123, 52166, 52190, 52227, 52256, 52279, 52293, 52310, 52320, 52333, 52372, 52385]
```

2026-12-02 51,759 → 2027-01-01 52,385（+626）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `59d8efe278fc` · [字段定义](../../DATASET.md)*
