# enthropy7/YSCV

⭐ 63 · Rust · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/enthropy7/YSCV) · 个人维护

**边缘设备 CPU 推理的纯 Rust 计算机视觉/深度学习框架**

纯 Rust 实现的计算机视觉与深度学习框架，由 19 个 crate 组成：182 个图像处理算子、39 层类型的神经网络训练（8 个优化器、autograd）、122 算子的 ONNX CPU 推理与 INT4/INT8 量化、LLM 生成（KV-cache/RoPE/GQA）、YOLOv8 检测与 DeepSORT/ByteTrack 跟踪识别、H.264/HEVC/AV1 视频解码。定位为边缘设备（树莓派、Rockchip/Allwinner SBC、ARM Cortex-A）上的 CPU 推理框架，目标成为 ONNX Runtime CPU execution provider 的直接替换；热路径为手写 SIMD（NEON/AVX/SSE）并按运行时检测的 ISA/微架构分派，编译为单个静态链接二进制，无 Python/C++ 依赖。当前为 work in progress，1.0.0 为去 WIP 里程碑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 一条 cargo add 即得图像处理、训练、ONNX 推理、检测跟踪、视频解码，零 Python/C++ 依赖
- 面向边缘 CPU：运行时按 ISA 与微架构分派手写 SIMD（603 个 target_feature 函数）
- RKNN NPU、wgpu/Metal GPU、OpenBLAS 为可选 feature；2,413 个测试覆盖 19 crates
- 提供面向 AI coding agent 的文档结构（per-crate README、cookbook、AGENTS.md）

## 适用场景

- 在树莓派/Rockchip 等边缘板卡上运行 ONNX 模型检测与跟踪
- 不依赖 Docker/CUDA/Python 的单二进制生产部署
- 在 Rust 项目中完成图像处理与神经网络训练

## 场景标签

`图像视频处理` `推理引擎` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L14: A complete computer vision and deep learning framework in pure Rust. One `cargo add yscv` gives you image processin
> L18: **YSCV is built for CPU inference on edge devices** — Raspberry Pi, Rockchip / Allwinner SBCs, drone boards, factor

## 星数曲线

```mermaid
xychart-beta
    title "enthropy7/YSCV 星数(近 6 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-27", "2026-11-30"]
    y-axis "stars" 56 --> 64
    line [58, 59, 57, 62, 63, 63]
```

2026-10-28 58 → 2026-11-30 63（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `955b7d667e1e` · [字段定义](../../DATASET.md)*
