# TianZerL/Anime4KCPP

⭐ 2,054 · C++ · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/TianZerL/Anime4KCPP) · 个人维护

**面向动画图像的 CNN 高性能放大工具**

Anime4KCPP v3 是基于 CNN 算法的动画图像放大工具，定位为简单高效。提供 CLI、GUI、视频模块及 AviSynth/VapourSynth/DirectShow 滤镜和 Python/C 绑定，可在浏览器通过 WebAssembly（Playground）放大图像。核心支持 OpenCL、CUDA、多指令集（SSE/AVX/NEON/RVV 等）加速，通过 CMake 从源码构建，可选编译模块众多。视频模块采用 GPLv3，其余为 MIT。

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

- 基于 CNN 的动画放大算法，CLI/GUI/视频模块/滤镜多形态构建
- 支持 OpenCL 与 CUDA GPU 加速及 x86/ARM/RISC-V 等多架构指令集自动检测
- 提供 AviSynth、VapourSynth、DirectShow 滤镜与 Python/C 绑定
- 浏览器端 WebAssembly Playground 在线放大图像

## 适用场景

- 放大动画图片或视频以提升分辨率
- 在视频处理管线中通过 AviSynth/VapourSynth 滤镜调用放大
- 在浏览器中快速对图片进行放大处理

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d8ea112d9e98` · [字段定义](../../DATASET.md)*
