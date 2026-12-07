# kornia/kornia-rs

⭐ 772 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/kornia/kornia-rs) · [官网](https://docs.rs/kornia) · 组织维护 · 中文 README

**Rust 底层 3D/图像视觉库：为 Rust 与 Python 提供图像 I/O 与处理**

面向 Rust 与 Python 双语言的底层计算机视觉库：提供多格式图像读取（JPEG/PNG/TIFF/EXR 等）、SIMD 加速的缩放与颜色变换、V4L2 相机捕获与视频写入、GPU 颜色转换与融合式 CUDA 预处理，并通过 DLPack/CUDA Array Interface 与 PyTorch、TensorRT 零拷贝互操作；另含仿射光束平差求解。Rust 端经 Cargo 引入，Python 端以 PyO3/Maturin 打包发布 wheel，支持 Python 3.9–3.15 包括自由线程构建。CUDA 路径为可选，无 NVIDIA GPU 时 CPU 算子照常运行；v4l/turbojpeg/gstreamer 等系统依赖按功能可选安装。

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

- 同一 Image API 按 CPU/CUDA 数据驻留自动分派，无需独立 GPU 类型
- DLPack 与 __cuda_array_interface__ 与 PyTorch 零拷贝互操作
- Preprocessor 将 resize/normalize/HWC→CHW 融合为单 CUDA kernel，适配实时相机管线
- PyO3/Maturin 打包，覆盖 Linux(amd64/arm64, 含 Jetson)/macOS/Windows

## 适用场景

- 在 Rust 实时管线中做图像解码、缩放与颜色转换
- 相机帧在 GPU 上完成预处理后零拷贝送入 TensorRT 推理
- Python 侧读取 uint16 深度图/科学影像并转 numpy/torch
- 多视图仿射相机矩阵与 3D 点的光束平差优化

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: The `kornia` crate is a low-level computer vision library for Rust 🦀
> L15: Fast, thread-safe image I/O and processing with a single API that runs on the CPU or an NVIDIA GPU — the same `Imag
> L48: - 🐍 Python bindings via PyO3/Maturin, packaged for Linux (amd64/arm64, incl. Jetson), macOS and Windows; the same w

## 星数曲线

```mermaid
xychart-beta
    title "kornia/kornia-rs 星数(近 18 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 737 --> 775
    line [740, 751, 752, 753, 754, 755, 756, 758, 757, 758, 761, 762, 763, 765, 769, 770, 771, 772]
```

2026-11-07 740 → 2026-12-07 772（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `47b21c582e38` · [字段定义](../../DATASET.md)*
