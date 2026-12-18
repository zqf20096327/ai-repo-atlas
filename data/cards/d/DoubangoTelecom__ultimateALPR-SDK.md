# DoubangoTelecom/ultimateALPR-SDK

⭐ 756 · C++ · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/DoubangoTelecom/ultimateALPR-SDK) · [官网](https://www.doubango.org/webapps/alpr/) · 组织维护

**面向嵌入式与服务器的离线车牌识别（ANPR/ALPR）SDK**

UltimateALPR 是 DoubangoTelecom 的 ANPR/ALPR SDK，设计为在嵌入式设备（摄像头、ARM64 移动设备）与 X86_64 服务器上离线运行，使用量化模型（QUINT8）控制内存占用。支持 TensorFlow Lite、OpenVINO、NVIDIA TensorRT、Hailo SDK、RKNPU2、ONNX Runtime 等多个深度学习框架以适配 GPU/NPU。提供 C++、C#、Java、Python API，samples 目录含预构建应用。除车牌识别外还提供夜间图像增强（IENV）、车牌国家识别（LPCI）、车辆颜色/品牌型号/车身风格识别、方向跟踪与车速估计。无需注册或许可密钥，代码克隆即可测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多后端：TensorFlow Lite、OpenVINO、TensorRT、Hailo、RKNPU2、ONNX Runtime
- 量化模型（QUINT8）在 ARM64 与 x86_64 设备上离线运行
- C++/C#/Java/Python 四种语言 API 与预构建示例应用
- 附带功能：夜间增强、车牌国家识别、车辆颜色/品牌型号/车身风格识别、方向跟踪与车速估计

## 适用场景

- 在 Jetson、树莓派、Orange Pi 等边缘设备上做离线车牌识别
- 在 Android 设备上集成车牌识别功能
- 需要车辆附加信息（颜色、品牌型号、车速）的停车场/交通场景

## 场景标签

`目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L17: **UltimateALPR** is a highly optimized ANPR / ALPR (Automatic Number/License Plate Recognition) SDK designed to run
> L19: The SDK supports multiple deeplearning frameworks (Tensorflow Lite, OpenVINO, NVIDIA TensorRT, Hailo SDK, RKNPU2, O
> L23:  - NVIDIA GPUs (Desktop, Jetson...) via ONNX Runtime (cuda) and TensorRT

## 星数曲线

```mermaid
xychart-beta
    title "DoubangoTelecom/ultimateALPR-SDK 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 748 --> 757
    line [750, 751, 749, 750, 751, 752, 754, 753, 754, 755, 756, 756]
```

2026-11-19 750 → 2026-12-18 756（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ba2b3040acd8` · [字段定义](../../DATASET.md)*
