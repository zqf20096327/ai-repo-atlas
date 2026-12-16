# TianZerL/Anime4KCPP

⭐ 2,052 · C++ · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/TianZerL/Anime4KCPP) · 个人维护

**基于 CNN 的动漫图像视频超分辨率放大工具**

Anime4KCPP v3 是使用 CNN 算法的动漫内容超分辨率放大器，支持图像与视频模块。提供 CLI、Qt GUI、WASM 浏览器端 Playground、AviSynth/VapourSynth/DirectShow 滤镜及 Python 绑定等多种使用形式。核心支持 OpenCL 与 CUDA 加速，可针对 x86/ARM/RISC-V 等多种指令集自动检测启用 SIMD。需通过 CMake 从源码构建，视频模块在 GPLv3 下许可，其余模块为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CNN 算法超分辨率，支持图像与视频处理
- OpenCL 与 CUDA GPU 加速
- 多形态交付：CLI、Qt GUI、WASM 浏览器版、AviSynth/VapourSynth/DirectShow 滤镜、Python 绑定
- 广泛的 SIMD 指令集支持（SSE/AVX/NEON/RVV 等）并自动检测

## 适用场景

- 放大动漫图片以提升清晰度
- 在浏览器中对动漫图像做超分处理
- 将超分滤镜集成到 AviSynth/VapourSynth 视频处理流程

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: Anime4KCPP is a high performance anime upscaler.
> L9: Anime4KCPP v3 uses CNN based algorithm, and aims to be simple and efficient.
> L12: Use Anime4KCPP Playground to upscale images in your browser with WebAssembly.

## 星数曲线

```mermaid
xychart-beta
    title "TianZerL/Anime4KCPP 星数(近 10 点)"
    x-axis ["2026-11-17", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-16"]
    y-axis "stars" 2045 --> 2052
    line [2047, 2046, 2047, 2046, 2047, 2049, 2050, 2049, 2051, 2051]
```

2026-11-17 2,047 → 2026-12-16 2,051（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9f5d0c47090f` · [字段定义](../../DATASET.md)*
