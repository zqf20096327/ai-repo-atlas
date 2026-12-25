# TianZerL/Anime4KCPP

⭐ 2,057 · C++ · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/TianZerL/Anime4KCPP) · 个人维护

**基于 CNN 的动漫图像/视频超分辨率放大工具**

Anime4KCPP 是一个面向动漫图像放大的 C++ 项目，v3 采用基于 CNN 的算法，提供 CLI、可选 Qt GUI、视频模块（基于 FFmpeg 库）以及 AviSynth/VapourSynth/DirectShow 滤镜与 Python/C 绑定。通过 CMake 从源码构建，支持 Windows/Linux/macOS/Termux/WASM，可通过 OpenCL 或 CUDA 启用 GPU 加速，并提供多种 CPU SIMD 指令集的自动检测选项。浏览器端另有基于 WebAssembly 的 Playground 可直接放大图片。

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

- CNN 算法的动漫图像放大，支持浏览器 WebAssembly 运行
- OpenCL/CUDA GPU 加速与多 CPU SIMD 指令集自动检测
- 以滤镜形式集成 AviSynth/VapourSynth/DirectShow，提供 Python 绑定
- 支持 Windows/Linux/macOS/Termux/WASM 多平台构建

## 适用场景

- 放大动漫截图和图片
- 批量处理动漫视频的分辨率提升
- 在视频播放管线中通过 AviSynth/VapourSynth 滤镜调用放大

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: Anime4KCPP is a high performance anime upscaler.
> L9: Anime4KCPP v3 uses CNN based algorithm, and aims to be simple and efficient.

## 星数曲线

```mermaid
xychart-beta
    title "TianZerL/Anime4KCPP 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2045 --> 2058
    line [2046, 2047, 2049, 2050, 2049, 2051, 2052, 2053, 2054, 2055, 2057, 2057]
```

2026-11-26 2,046 → 2026-12-25 2,057（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3424769eb9bf` · [字段定义](../../DATASET.md)*
