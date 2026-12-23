# kornia/kornia-rs

⭐ 779 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/kornia/kornia-rs) · [官网](https://docs.rs/kornia) · 组织维护 · 中文 README

**Rust 底层 3D/图像处理库，提供零拷贝对接 ML 推理的图像 I/O 与预处理**

面向 Rust 与 Python 的底层计算机视觉库：提供 libjpeg-turbo 解码、SIMD(NEON/AVX2) 内核的图像读写与处理（灰度/缩放/裁剪/旋转等）、V4L2 相机采集、GPU 颜色转换与融合 CUDA 预处理核（NV12/YUYV→归一化 CHW），并经 DLPack 与 CUDA Array Interface 与 PyTorch/TensorRT 零拷贝互操作；另有仿射光束平差求解。Python 侧经 PyO3/Maturin 发布预编译 wheel（Linux amd64/arm64 含 Jetson、macOS、Windows），同一 wheel 无 GPU 时运行 CPU 路径；从 sdist 源码安装需 Rust 工具链、C 编译器、nasm 与 cmake。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单套 Image API 按数据驻留分发 CPU/CUDA，无独立 GPU 类型
- DLPack/__cuda_array_interface__ 与 PyTorch 零拷贝互传
- Preprocessor 将 resize+normalize+HWC→CHW 融合为单 CUDA 核
- V4L2 相机采集与 Jetson wheel 支持

## 适用场景

- 实时相机流水线中 GPU 常驻预处理后直接喂推理引擎
- Rust 工程中的图像读写与 SIMD 加速处理
- 深度图等 uint16 科学图像的无损存取
- 多视点仿射相机的光束平差优化

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: The `kornia` crate is a low-level computer vision library for Rust 🦀
> L15: Fast, thread-safe image I/O and processing with a single API that runs on the CPU or an NVIDIA GPU — the same `Imag
> L44: - ⚡ Fast image I/O and processing: libjpeg-turbo decoding and SIMD (NEON/AVX2) kernels.
> L47: - 🎥 Real-time ready: V4L2 camera capture and a fused NV12/YUYV → normalized CHW CUDA kernel for inference.

## 星数曲线

```mermaid
xychart-beta
    title "kornia/kornia-rs 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-23"]
    y-axis "stars" 756 --> 781
    line [758, 761, 762, 763, 765, 769, 770, 771, 772, 775, 776, 778, 779, 779]
```

2026-11-24 758 → 2026-12-23 779（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `271e45d92c22` · [字段定义](../../DATASET.md)*
