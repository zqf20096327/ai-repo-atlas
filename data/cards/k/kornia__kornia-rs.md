# kornia/kornia-rs

⭐ 784 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/kornia/kornia-rs) · [官网](https://docs.rs/kornia) · 组织维护

**Rust 底层 3D/图像处理库，带 Python 绑定与 CUDA 预处理**

以 Rust 编写的低层计算机视觉库，提供线程安全的图像读取（支持 JPEG/PNG/TIFF/WebP 等 15 种格式）、处理（灰度、缩放、旋转、裁剪等）、相机捕获（V4L2）、光束法平差（bundle adjustment）。同一套 Image API 按 CPU/NVIDIA GPU 自动分发，通过 DLPack 与 CUDA Array Interface 零拷贝对接 PyTorch/TensorRT。通过 PyO3/Maturin 暴露部分 API 为 Python 包 kornia-rs，发布 Linux/macOS/Windows 预编译 wheel；从 sdist 安装需 Rust 工具链、C 编译器、nasm 与 cmake。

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

- 同一 Image API 在 CPU 与 NVIDIA GPU 上按数据所在位置分发
- DLPack / __cuda_array_interface__ 与 PyTorch 零拷贝互操作
- Preprocessor 将 resize/normalize/HWC→CHW 融合为单 CUDA kernel
- 支持 uint16 深度图、AprilTag 检测、FAST 特征检测与仿射光束法平差

## 适用场景

- 为机器人/实时相机流水线做 GPU 常驻的推理前预处理
- 在 Rust 项目中做高性能图像 I/O 与处理
- 在 Python 中以 numpy/tensor 读写 uint16 深度图与科学图像
- 多视角相机的仿射光束法平差求解

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: The `kornia` crate is a low-level computer vision library for Rust 🦀
> L15: Fast, thread-safe image I/O and processing with a single API that runs on the CPU or an NVIDIA GPU — the same `Imag
> L86: pip install kornia-rs

## 星数曲线

```mermaid
xychart-beta
    title "kornia/kornia-rs 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 759 --> 786
    line [761, 762, 763, 765, 769, 770, 771, 772, 775, 776, 778, 779, 781, 783, 784]
```

2026-11-27 761 → 2026-12-26 784（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6829795bd381` · [字段定义](../../DATASET.md)*
