# enthropy7/YSCV

⭐ 64 · Rust · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/enthropy7/YSCV) · 个人维护

**面向边缘设备的 Rust ONNX 计算机视觉推理框架**

YSCV 是一组 Rust crate 工作区，直接在 Rust 中运行 ONNX 模型，CPU 推理路径不依赖 Python 解释器或 ONNX Runtime。由十个公共 crate 组成，覆盖张量、卷积/矩阵乘/attention 内核、图像处理、视频 I/O（H.264/HEVC/AV1、摄像头）、YOLO 检测解码（letterboxing、NMS）。部署支持 ARM64/x86 运行时 SIMD 选择、OpenBLAS/Accelerate 后端、wgpu（Vulkan/Metal/DX12）GPU 与 Rockchip NPU。通过 crates.io 与 cargo 安装，需 Rust 1.94+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust CPU 推理路径，无需 Python 或 ONNX Runtime
- 十个 crate 拆分：tensor/kernels/imgproc/video/detect 等
- 多硬件后端：SIMD、OpenBLAS、wgpu GPU、Metal/MPSGraph、Rockchip NPU
- 提供 YOLO 解码、NMS 与检测预处理工具链

## 适用场景

- 在 ARM/x86 边缘设备上部署 ONNX 视觉模型推理
- Rust 应用中集成图像处理、视频帧读取与目标检测流水线
- 在 Rockchip NPU 上运行 RKNN 模型做硬件编码与推理

## 场景标签

`图像视频处理` `目标检测` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L9: YSCV runs ONNX models in Rust, with a focus on CPU inference on ARM and
> L64: |yscv-onnx|ONNX loading, graph optimization, CPU inference, quantization and optional hardware backends|
> L89: |ARM64 or x86 CPU|Start with defaults. SIMD paths are selected at runtime.|

## 星数曲线

```mermaid
xychart-beta
    title "enthropy7/YSCV 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-03", "2026-12-25"]
    y-axis "stars" 61 --> 65
    line [62, 63, 64, 64]
```

2026-11-26 62 → 2026-12-25 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9d996a7043a0` · [字段定义](../../DATASET.md)*
