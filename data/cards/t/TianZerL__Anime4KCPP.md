# TianZerL/Anime4KCPP

⭐ 2,055 · C++ · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/TianZerL/Anime4KCPP) · 个人维护

**高性能动漫图像/视频超分辨率放大工具**

基于 CNN 算法的动漫画面超分辨率工具，支持图像与视频放大，提供 CLI、Qt GUI、WebAssembly 浏览器版（Playground）以及 AviSynth/VapourSynth/DirectShow 滤镜等多种使用形态。核心支持 OpenCL/CUDA GPU 加速与 SSE/AVX/NEON 等 SIMD 指令集加速，通过 CMake 从源码构建，可编译为 Python/C 绑定。视频模块依赖 FFmpeg 库且采用 GPLv3 许可，其余模块为 MIT 许可。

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

- CNN 算法的图像与视频动漫放大
- 支持 OpenCL 与 CUDA GPU 加速及多平台 SIMD 指令集（SSE/AVX/NEON/RVV 等）
- 多形态发布：CLI、Qt GUI、WASM 浏览器版、AviSynth/VapourSynth/DirectShow 滤镜、Python/C 绑定
- 支持 Windows/Linux/macOS/Termux/WASM 多平台构建

## 适用场景

- 放大动漫风格图片提升清晰度
- 处理动漫视频的分辨率转换
- 在浏览器中通过 WebAssembly 直接放大图片
- 嵌入视频处理流程（AviSynth/VapourSynth 滤镜）

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: Anime4KCPP is a high performance anime upscaler.
> L9: Anime4KCPP v3 uses CNN based algorithm, and aims to be simple and efficient.
> L12: Use Anime4KCPP Playground to upscale images in your browser with WebAssembly.

## 星数曲线

```mermaid
xychart-beta
    title "TianZerL/Anime4KCPP 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2045 --> 2056
    line [2046, 2047, 2046, 2047, 2049, 2050, 2049, 2051, 2052, 2053, 2054, 2055]
```

2026-11-21 2,046 → 2026-12-20 2,055（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b1b8018e3e61` · [字段定义](../../DATASET.md)*
