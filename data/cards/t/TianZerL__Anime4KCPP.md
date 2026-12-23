# TianZerL/Anime4KCPP

⭐ 2,055 · C++ · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/TianZerL/Anime4KCPP) · 个人维护

**动画图像/视频超分辨率放大工具，基于 CNN 算法**

基于 CNN 算法的动画超分辨率工具，目标为简洁与效率。提供 CLI、GUI（Qt）、视频模块（FFmpeg 库）等多种构建形态，并可作为 AviSynth/VapourSynth 滤镜、DirectShow 滤镜（仅 Windows）及 Python/C 绑定构建；核心支持 OpenCL 与 CUDA 加速，可通过 WASM 在浏览器运行（Playground）。全部从源码以 CMake 构建，支持 x86/ARM/RISC-V 等多种 SIMD 指令集自动检测。视频模块采用 GPLv3，其余模块 MIT。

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

- CNN 算法的图像/视频动画超分辨率
- OpenCL 与 CUDA GPU 加速构建选项
- 多形态输出：CLI/GUI/视频模块/AviSynth/VapourSynth/DirectShow 滤镜/Python 绑定
- 浏览器 WebAssembly Playground 在线放大图像

## 适用场景

- 放大动画图片和视频
- 在播放器中通过 AviSynth/VapourSynth/DirectShow 滤镜实时放大
- 在浏览器里快速放大单张图片

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: Anime4KCPP is a high performance anime upscaler.
> L9: Anime4KCPP v3 uses CNN based algorithm, and aims to be simple and efficient.
> L12: Use Anime4KCPP Playground to upscale images in your browser with WebAssembly.

## 星数曲线

```mermaid
xychart-beta
    title "TianZerL/Anime4KCPP 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 2045 --> 2056
    line [2046, 2047, 2049, 2050, 2049, 2051, 2052, 2053, 2054, 2055, 2055]
```

2026-11-24 2,046 → 2026-12-23 2,055（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `29956f31bf1a` · [字段定义](../../DATASET.md)*
