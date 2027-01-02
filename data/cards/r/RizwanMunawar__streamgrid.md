# RizwanMunawar/streamgrid

⭐ 17 · Python · AGPL-3.0 · 推送 2026-11-05 · [GitHub](https://github.com/RizwanMunawar/streamgrid) · 个人维护

**多路视频流网格展示与实时 YOLO 目标检测工具**

基于 Ultralytics YOLO 的多路视频流推理工具：在网格布局中同时显示多路视频流并逐路运行实时目标检测。采集、推理、显示三阶段独立节流，每路摄像头带有限缓冲；实时流默认 latest 缓冲模式，离线无损处理可用 fifo。支持加载导出的 ONNX/OpenVINO/TensorRT 模型路径，内置 headless 基准测试并可输出结果 JSON。通过 PyPI 安装，提供 Python API 与 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 网格布局同时显示多路视频流并运行实时检测
- 采集/推理/显示独立节流，每路摄像头有限缓冲
- 可加载 ONNX、OpenVINO、TensorRT 导出的模型路径
- 内置 headless 基准测试，输出结果 JSON

## 适用场景

- 多摄像头监控画面的并排展示与目标检测
- 为智能仪表盘接入多路视频流实时分析
- 对不同流数/分辨率配置做离线基准测试

## 场景标签

`目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Ultra-fast multi-stream video display, Run real-time object detection across multiple video feeds with real-time spe
> L40: StreamGrid now includes independently paced capture, inference and display, plus per-camera bounded buffers and hea

## 星数曲线

```mermaid
xychart-beta
    title "RizwanMunawar/streamgrid 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-03 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b6107f052df4` · [字段定义](../../DATASET.md)*
