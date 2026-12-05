# kornia/kornia-rs

⭐ 770 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/kornia/kornia-rs) · [官网](https://docs.rs/kornia) · 组织维护 · 中文 README

**面向视觉/机器人开发者的 Rust 底层 3D 计算机视觉库**

Rust 编写的低层级计算机视觉库，提供图像 I/O 与处理（libjpeg-turbo 解码、SIMD NEON/AVX2 内核）、视频采集（V4L2/gstreamer）、AprilTag 与 FAST 特征检测等。同一 API 在 CPU 或 NVIDIA GPU 上分发执行，通过 DLPack 与 CUDA Array Interface 与 PyTorch、TensorRT 零拷贝交互，并提供将相机帧融合为归一化模型输入的 CUDA Preprocessor。经 PyO3/Maturin 提供 Python 绑定，用户为从事实时视觉管线的开发者。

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

- 同一 Image/算子在 CPU 或 NVIDIA GPU 上按数据驻留分发，无需独立 GPU 类型
- DLPack 与 __cuda_array_interface__ 与 PyTorch 零拷贝交互
- fused Preprocessor 将 resize/normalize/HWC→CHW 融合为单个 CUDA kernel
- 支持 AVIF/BMP/JPEG/PNG/TIFF 等 15 种图像格式读取与 uint16 深度图

## 适用场景

- 为实时相机推理管线做 GPU 驻留图像预处理
- Rust 项目中的线程安全图像读写与处理
- 读取 uint16 深度图并转成 numpy/PyTorch 张量
- 仿射相机矩阵与 3D 点的联合光束平差优化

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: The `kornia` crate is a low-level computer vision library for Rust 🦀
> L15: Fast, thread-safe image I/O and processing with a single API that runs on the CPU or an NVIDIA GPU — the same `Imag

## 星数曲线

```mermaid
xychart-beta
    title "kornia/kornia-rs 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 737 --> 773
    line [746, 740, 751, 752, 753, 754, 755, 756, 758, 757, 758, 761, 762, 763, 765, 769, 770]
```

2026-11-02 746 → 2026-12-05 770（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d8b60989a3b0` · [字段定义](../../DATASET.md)*
