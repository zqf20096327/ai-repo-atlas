# skywalker-lt/yolo-master-edge

⭐ 91 · Swift · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/skywalker-lt/yolo-master-edge) · 个人维护

**多后端跨平台 YOLO 检测/分割边缘推理运行时**

以单一 C++ 核心为 YOLO-Master 等实时目标检测模型提供边缘推理运行时，后端涵盖 ONNX Runtime、NCNN、MNN、TensorRT 与 Core ML，覆盖 Linux/Windows/macOS/Jetson/iOS/Android。运行时从模型元数据自动探测格式、类别名与输入尺寸；附带 BoT-SORT/ByteTrack 跟踪、SAHI 切片推理、`--bench` 基准与 mAP 评分、REST/WebSocket API 服务。CLI 需 CMake 从源码编译并依赖外部 SDK；iOS 走 App Store 分发，Linux/Windows 有预构建包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制集成 ONNX Runtime/NCNN/MNN 三后端，自动探测模型格式与输入尺寸
- 覆盖 iOS（App Store）、Android（ncnn/Vulkan、QNN NPU）等 6 个平台
- 内置 BoT-SORT/ByteTrack 跟踪、SAHI 切片推理与标注导出（YOLO/COCO/VOC）
- REST + WebSocket API 服务，带 Prometheus 指标与 Docker 镜像

## 适用场景

- 在 Jetson、Android NPU 等边缘设备上部署检测/分割模型
- 对 VisDrone 类小目标密集场景做切片推理与跟踪
- 将检测模型封装为 REST/WebSocket 推理服务
- 跨后端做推理基准与精度对比（mAP50-95）

## 场景标签

`目标检测` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L20: This project provides a universal inference runtime for YOLO-Master and many other modern real-time object-detectio
> L36: - **Universal CLI Binary for Linux and Windows:** A single executable integrates **ONNX Runtime**, **NCNN** and **M

## 星数曲线

```mermaid
xychart-beta
    title "skywalker-lt/yolo-master-edge 星数(近 21 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 99
    line [11, 20, 25, 30, 33, 36, 39, 45, 48, 52, 55, 61, 62, 64, 68, 74, 76, 80, 89, 91, 91]
```

2026-12-09 11 → 2027-01-02 91（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a08ce3cc9e5f` · [字段定义](../../DATASET.md)*
