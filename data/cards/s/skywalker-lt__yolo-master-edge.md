# skywalker-lt/yolo-master-edge

⭐ 45 · Swift · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/skywalker-lt/yolo-master-edge) · 个人维护

**YOLO 检测/分割模型的跨平台边缘推理运行时**

以单一 C++ 核心为 YOLO-Master 等检测与分割模型提供通用推理运行时，后端覆盖 TensorRT、ONNX Runtime、ncnn、MNN 与 Core ML，运行于 Linux、Windows、macOS、Jetson、iOS 与 Android，支持 CPU/CUDA/MPS/NPU。自动探测模型格式、类别名与输入尺寸；内置 BoT-SORT/ByteTrack 跟踪、切片推理、基准测试与端内 mAP 评分；另提供 REST+WebSocket API 服务器（Docker 镜像）与 iOS App Store 应用，全端侧运行、无网络请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 C++ 核心对接 5 种推理后端（TensorRT/ORT/ncnn/MNN/Core ML），覆盖 6 个平台
- 内置 BoT-SORT/ByteTrack 多目标跟踪与 `--bench` 冷启动/持续基准模式
- 端内 mAP 评分器与统一 `yolomaster-bench/v1` JSON 基准输出
- API 服务器支持模型运行时加载/卸载、Prometheus 指标与 API key

## 适用场景

- 在 Jetson、手机 NPU 等边缘设备上端侧部署 YOLO 检测与分割
- 对不同推理后端做统一的延迟与精度基准对比
- 视频流上的实时多目标跟踪推理
- 以 API 服务器形式将检测模型接入生产服务

## 场景标签

`目标检测` `推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: This project provides a universal inference runtime for YOLO-Master object-detection models, leveraging, ONNX Runtim
> L41: - **🎥 Tracking:** `--track botsort|bytetrack` on video (Kalman, two-stage IoU association, BoT-SORT camera-motion c
> L91: - `POST /v1/infer` (JSON, YOLO txt, COCO JSON or annotated JPEG), `POST /v1/infer/batch`, `POST /v1/video` (NDJSON 

## 星数曲线

```mermaid
xychart-beta
    title "skywalker-lt/yolo-master-edge 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 8 --> 48
    line [11, 20, 25, 30, 33, 36, 39, 45]
```

2026-12-09 11 → 2026-12-18 45（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `5b4221a3d750` · [字段定义](../../DATASET.md)*
