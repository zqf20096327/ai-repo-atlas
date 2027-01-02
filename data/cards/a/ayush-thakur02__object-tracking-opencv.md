# ayush-thakur02/object-tracking-opencv

⭐ 12 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/ayush-thakur02/object-tracking-opencv) · [官网](https://ayush-thakur02.github.io) · 个人维护

**给开发者看的 YOLOv4 检测+质心跟踪教学演示**

一个紧凑的目标检测与质心跟踪演示项目：YOLOv4 通过 OpenCV 的 DNN 模块（cv2.dnn_DetectionModel）执行推理，配一个贪心最近质心关联跟踪器在帧间维持唯一轨迹 ID，支持 CPU 回退与可选 CUDA 后端，可输出标注 MP4 或实时显示。定位为教学基线，不含卡尔曼滤波、外观重识别或现代多目标跟踪模型；CUDA 路径要求 OpenCV 带 CUDA 支持，需 Python 3.9+。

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

- YOLOv4 通过 cv2.dnn_DetectionModel 完成推理
- 贪心最近质心关联并分配唯一轨迹 ID
- 可选 CUDA 后端，CPU 为默认回退
- 输出标注 MP4 或实时窗口显示

## 适用场景

- 学习目标检测与质心跟踪的基础实现
- 在演示视频上跑通检测加跟踪流程
- 作为实现 SORT 等运动模型前的起点代码

## 场景标签

`目标检测` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L6: A compact object-detection and centroid-tracking demo. YOLOv4 runs through OpenCV's DNN
> L12: - YOLOv4 inference through `cv2.dnn_DetectionModel`.
> L17: The tracker is an educational baseline. It does not use a Kalman filter, appearance

## 星数曲线

```mermaid
xychart-beta
    title "ayush-thakur02/object-tracking-opencv 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2027-01-01 12 → 2027-01-02 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6c3edb68664c` · [字段定义](../../DATASET.md)*
