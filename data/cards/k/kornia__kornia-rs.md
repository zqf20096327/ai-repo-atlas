# kornia/kornia-rs

⭐ 790 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/kornia/kornia-rs) · [官网](https://docs.rs/kornia) · 组织维护 · 中文 README

**Rust 底层 3D 计算机视觉库，含 Python 绑定**

kornia 是 Rust 编写的底层计算机视觉库，提供图像 I/O（libjpeg-turbo 解码、15 种格式读取）、图像处理（灰度/缩放/旋转/裁剪/归一化）、视频捕获与写入、AprilTag 与 FAST 特征检测、仿射光束平差等。同一 API 在 CPU 或 NVIDIA GPU 上分发执行，通过 DLPack 与 CUDA Array Interface 零拷贝交接 PyTorch/TensorRT。提供 PyO3/Maturin 生成的 Python 绑定，Linux/macOS/Windows 有预编译 wheel；Python API 仅暴露 Rust API 子集，sdist 安装需 Rust 工具链、C 编译器、nasm 与 cmake。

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

- 同一 Image 与算子在 CPU/GPU 按数据驻留分发，无独立 GPU 类型
- DLPack 与 __cuda_array_interface__ 与 PyTorch 零拷贝互操作
- Preprocessor 将 NV12/YUYV→归一化 CHW 融合为单 CUDA kernel
- 支持 Python 3.9–3.15 含自由线程构建，wheel 覆盖 amd64/arm64/Jetson

## 适用场景

- 实时相机管线中将帧 fused 预处理后直接送推理引擎
- Rust 项目中做多格式图像读写与 SIMD 加速处理
- Python 中对深度图等 uint16 科学图像做无损编解码
- 多相机多视角场景做仿射光束平差优化

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: The `kornia` crate is a low-level computer vision library for Rust 🦀
> L15: Fast, thread-safe image I/O and processing with a single API that runs on the CPU or an NVIDIA GPU — the same `Imag
> L47: - 🎥 Real-time ready: V4L2 camera capture and a fused NV12/YUYV → normalized CHW CUDA kernel for inference.

## 星数曲线

```mermaid
xychart-beta
    title "kornia/kornia-rs 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 761 --> 792
    line [763, 765, 769, 770, 771, 772, 775, 776, 778, 779, 781, 783, 784, 785, 789, 790]
```

2026-12-02 763 → 2027-01-01 790（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c991b24287d2` · [字段定义](../../DATASET.md)*
