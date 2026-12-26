# taylanates24/object_detection_and_tracking

⭐ 11 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/taylanates24/object_detection_and_tracking) · 个人维护

**面向自动驾驶的实时目标检测与跟踪流水线**

在 BDD100K 数据集上微调的 COCO 预训练 YOLOX-x 模型，经 mmdetection 转 TensorRT 后执行推理；跟踪部分基于 SORT 算法，用常速 Kalman 滤波预测、IoU+匈牙利算法匹配，时间以秒计并可按帧率跳帧。提供 git clone + Docker 构建的运行方式，跟踪器可脱离检测器独立作为 Python 库使用；CI 用 13 个合成场景做 HOTA/IDF1/MOTA 回归门槛。注意 Docker 镜像仅适用于 v0-legacy 标签，本地检查需 Python 3.12。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- YOLOX-x 在 BDD100K 微调（32.7 box-AP）并转换为 TensorRT 推理
- SORT 式跟踪：Kalman 滤波预测 + IoU/匈牙利匹配，时间以秒为单位
- 跟踪器可独立使用（from tracking import Tracker）
- CI 内置合成场景精度门槛（HOTA/IDF1/MOTA）

## 适用场景

- 自动驾驶视频中的车辆/道路使用者检测与跟踪
- 将 mmdetection 模型转 TensorRT 后做实时推理
- 需要独立可复用的多目标跟踪 Python 组件

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L1: # Real-Time Object Detection and Tracking with SORT Algorithm, Kalman Filter and TensorRT
> L8: In this repository, a COCO pre-trained YOLOX-x model is finetuned on BDD100K dataset. You can fine-tune any model th
> L71: The detector is a TensorRT module of YOLOX-x. For every frame, `tracking.Tracker`:

## 星数曲线

```mermaid
xychart-beta
    title "taylanates24/object_detection_and_tracking 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-24 11 → 2026-12-26 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `eea1304841bc` · [字段定义](../../DATASET.md)*
