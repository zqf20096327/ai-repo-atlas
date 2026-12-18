# TianZerL/Anime4KCPP

⭐ 2,053 · C++ · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/TianZerL/Anime4KCPP) · 个人维护

**面向动漫图像/视频的 CNN 超分辨率放大工具**

基于 CNN 算法的动漫画面放大器，以 C++ 实现，定位为简单高效。核心以库形式构建，附带 CLI、Qt GUI、视频模块，以及 AviSynth/VapourSynth/DirectShow 滤镜和 Python/C 绑定；支持 OpenCL 与 CUDA 加速及多种 CPU SIMD 指令集，并提供 WebAssembly 的浏览器端 Playground。全部通过 CMake 从源码构建，各模块可按 CMake 选项裁剪；视频模块采用 GPLv3 许可，其余模块为 MIT。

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

- CNN 算法的动漫超分辨率放大，支持图像与视频
- 支持 OpenCL/CUDA GPU 加速与 x86/ARM/RISC-V 等多种 SIMD 指令集
- 提供 CLI、GUI、AviSynth/VapourSynth/DirectShow 滤镜、Python/C 绑定多种形态
- 浏览器端 WebAssembly Playground 可直接放大图像

## 适用场景

- 放大动漫图片和视频画面
- 在播放器中通过 AviSynth/VapourSynth/DirectShow 滤镜实时放大
- 在浏览器里直接对图片做放大处理

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: Anime4KCPP is a high performance anime upscaler.
> L9: Anime4KCPP v3 uses CNN based algorithm, and aims to be simple and efficient.

## 星数曲线

```mermaid
xychart-beta
    title "TianZerL/Anime4KCPP 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2045 --> 2054
    line [2047, 2046, 2047, 2046, 2047, 2049, 2050, 2049, 2051, 2052, 2053]
```

2026-11-19 2,047 → 2026-12-18 2,053（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5b4d69c81e55` · [字段定义](../../DATASET.md)*
