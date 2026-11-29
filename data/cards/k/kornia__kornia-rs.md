# kornia/kornia-rs

⭐ 762 · Rust · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/kornia/kornia-rs) · [官网](https://docs.rs/kornia) · 组织维护 · 中文 README

**Rust 底层计算机视觉库：CPU/GPU 图像 I/O 与处理**

面向 Rust 与 Python 用户的低层计算机视觉库，提供线程安全的图像读取（AVIF/BMP/JPEG/PNG/TIFF/WebP 等格式）与处理算子（灰度转换、缩放、裁剪、旋转等）。同一 API 按数据所在位置在 CPU（SIMD NEON/AVX2、libjpeg-turbo）或 NVIDIA GPU（CUDA 内核）上执行；通过 DLPack 与 __cuda_array_interface__ 与 PyTorch/TensorRT 零拷贝互通，并提供相机采集到归一化输入的融合预处理内核。Python 绑定经 PyO3/Maturin 打包，支持 3.9–3.15。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 API 在 CPU 与 NVIDIA GPU 上调度执行
- DLPack/__cuda_array_interface__ 与 PyTorch 零拷贝互通
- 融合 NV12/YUYV→归一化 CHW 的单 CUDA 预处理内核
- 支持 free-threaded Python 构建下的线程安全使用

## 适用场景

- 为实时相机推理管线做 GPU 常驻预处理
- Rust 项目中的高性能图像读写与处理
- 机器人视觉中采集 V4L2 相机帧并送入模型

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L15: Fast, thread-safe image I/O and processing with a single API that runs on the CPU or an NVIDIA GPU — the same `Imag
> L46: - 🔌 Zero-copy ML interop: DLPack and `__cuda_array_interface__` to and from PyTorch, plus numpy views.
> L224: `Preprocessor` fuses resize, normalize and HWC→CHW into one CUDA kernel per

## 星数曲线

```mermaid
xychart-beta
    title "kornia/kornia-rs 星数(近 16 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28", "2026-11-29"]
    y-axis "stars" 738 --> 764
    line [743, 745, 746, 740, 751, 752, 753, 754, 755, 756, 758, 757, 758, 761, 762, 762]
```

2026-10-27 743 → 2026-11-29 762（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `a66d7d876bd2` · [字段定义](../../DATASET.md)*
