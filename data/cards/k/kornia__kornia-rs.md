# kornia/kornia-rs

⭐ 789 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/kornia/kornia-rs) · [官网](https://docs.rs/kornia) · 组织维护

**给 Rust/Python 开发者的低层 Rust 计算机视觉与图像 I/O 库**

以 Rust 编写的低层计算机视觉库，提供图像读取/写入（15 种格式）、灰度/缩放/旋转等处理操作、V4L2 相机采集、视频写入，以及仿射光束平差等几何求解。同一套 Image API 依据数据所在位置分发到 CPU 或 NVIDIA GPU；通过 DLPack 与 CUDA Array Interface 与 PyTorch、TensorRT 零拷贝互操作，并提供将 NV12 帧融合为归一化模型输入的 CUDA 预处理内核。经 PyO3/Maturin 提供 Python 绑定，wheel 覆盖 Linux/macOS/Windows；从 sdist 构建需 Rust 工具链、C 编译器、nasm 与 cmake。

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

- 同一 API 按数据驻留位置分发 CPU/CUDA 内核，无独立 GPU 类型
- DLPack 与 __cuda_array_interface__ 与 PyTorch 零拷贝互操作
- Preprocessor 将 resize/normalize/HWC→CHW 融合为单个 CUDA 内核
- libjpeg-turbo 解码与 NEON/AVX2 SIMD 内核，支持自由线程 Python 构建

## 适用场景

- 在 Rust 或 Python 中做高性能图像读写与处理
- 搭建 GPU 常驻的实时相机→预处理→推理管线
- 机器人/SLAM 场景中的相机标定与光束平差求解
- 多线程 Python 服务中并行调用图像操作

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
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 760 --> 791
    line [762, 763, 765, 769, 770, 771, 772, 775, 776, 778, 779, 781, 783, 784, 785, 789]
```

2026-12-01 762 → 2026-12-31 789（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `63c37f1d966f` · [字段定义](../../DATASET.md)*
