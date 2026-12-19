# kornia/kornia-rs

⭐ 779 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/kornia/kornia-rs) · [官网](https://docs.rs/kornia) · 组织维护

**Rust 低层 3D 计算机视觉库，含 Python 绑定与 GPU 预处理**

以 Rust 编写的低层计算机视觉库，提供线程安全的图像 I/O 与处理算子，同一 API 可在 CPU 或 NVIDIA GPU 上调度。通过 PyO3/Maturin 暴露 Python 绑定，借助 DLPack 与 CUDA Array Interface 与 PyTorch、TensorRT 零拷贝交互；Preprocessor 将 resize/normalize/HWC→CHW 融合为单个 CUDA kernel，面向实时相机推理管线。另含 AprilTag/FAST 检测示例与仿射光束平差模块。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 Image 与算子按数据驻留自动分派 CPU/CUDA kernel
- DLPack 与 __cuda_array_interface__ 与 PyTorch 零拷贝互通
- Preprocessor 单 kernel 融合预处理，直连推理引擎
- Wheel 覆盖 Linux（含 Jetson）/macOS/Windows，懒加载 CUDA

## 适用场景

- 为 Rust 或 Python 实时视觉管线做图像读取与处理
- 相机帧零拷贝送入 TensorRT/PyTorch 推理
- 多视图仿射相机矩阵与三维点的光束平差优化

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: The `kornia` crate is a low-level computer vision library for Rust 🦀
> L15: Fast, thread-safe image I/O and processing with a single API that runs on the CPU or an NVIDIA GPU — the same `Imag
> L46: - 🔌 Zero-copy ML interop: DLPack and `__cuda_array_interface__` to and from PyTorch, plus numpy views.

## 星数曲线

```mermaid
xychart-beta
    title "kornia/kornia-rs 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-19"]
    y-axis "stars" 755 --> 780
    line [758, 757, 758, 761, 762, 763, 765, 769, 770, 771, 772, 775, 776, 778, 778]
```

2026-11-20 758 → 2026-12-19 778（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8349d89378f5` · [字段定义](../../DATASET.md)*
