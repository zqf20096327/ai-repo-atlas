# CVCUDA/CV-CUDA

⭐ 2,741 · C++ · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/CVCUDA/CV-CUDA) · [官网](https://cvcuda.github.io) · 组织维护 · 中文 README

**GPU 加速的云规模图像处理库，服务 AI 视觉管线**

NVIDIA 与字节跳动合作起源的开源 GPU 加速计算机视觉算法库，为 AI 管线提供高吞吐、低延迟的图像/视频处理算子，覆盖 NVIDIA 云端、桌面与边缘平台。提供 C/C++ 与 Python 绑定，Python 支持 3.10–3.14，可与图像及 AI 框架配合使用；示例展示与 nvImageCodec 配合完成 GPU 端图像缩放。通过 PyPI wheel、Debian 包、tar 包安装或源码构建，仅支持 Linux x86_64/aarch64（含 Jetson），不支持原生 Windows（仅 WSL2）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPU 加速图像/视频处理算子库，支持云端/桌面/边缘平台
- C/C++ 与 Python 双语言绑定，Python 3.10–3.14 含 free-threaded
- 支持 CUDA 12 与 CUDA 13（cvcuda-cu12 / cvcuda-cu13 wheels）
- 兼容 Turing 至 Blackwell 等多种 NVIDIA GPU 架构与 Jetson 平台

## 适用场景

- 为 AI 视觉推理管线提供 GPU 端图像预处理/后处理
- 云端大规模图像与视频增强处理
- Jetson 边缘设备上的视觉处理加速

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L14: CV-CUDA is an open-source library of GPU-accelerated computer vision algorithms designed for speed and scalability.
> L36: Python bindings support Python 3.10 through 3.14, including free-threaded Python 3.14 (`3.14t`), on Linux x86_64 an

## 星数曲线

```mermaid
xychart-beta
    title "CVCUDA/CV-CUDA 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-15", "2026-12-22", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2736 --> 2742
    line [2737, 2738, 2739, 2738, 2739, 2740, 2741, 2741]
```

2026-12-03 2,737 → 2027-01-02 2,741（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d092122e4128` · [字段定义](../../DATASET.md)*
