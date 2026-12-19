# OuincheWinch/DiffusionBear

⭐ 50 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/OuincheWinch/DiffusionBear) · [官网](https://www.diffusionbear.com/) · 组织维护

**给 Apple Silicon Mac 用户的本地离线 AI 图像生成工作室**

面向 Apple Silicon Mac 的本地图像生成应用，基于 Apple MLX 框架和 Metal GPU 运行，支持 FLUX.1/2/3、SDXL、Qwen-Image 2.1 及 Edit/Turbo、Krea 2、Z-Image-Turbo、Bria FIBO 2.0/RMBG-3.0 等多个模型，覆盖文生图、图像编辑、生成式填充与背景移除。100% 本地运行，无账号、无 token、无按图计费；权重一次性下载后可完全离线使用。仅支持 macOS Apple Silicon，无 CUDA 或 CPU 路径。通过 zip 安装包分发，MIT 许可，另提供 Agentic API（POST /api/generate）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 MLX/Metal，仅 Apple Silicon，权重下载后 100% 离线运行
- 支持 20+ 本地 MLX 引擎：FLUX 系列、SDXL、Qwen-Image 2.1、Krea 2、Z-Image-Turbo 等
- LiteCa 残差缓存与 FP16 精度切换等推理加速机制，附 M1/M4 基准数据
- 生成式填充、参考图编辑、RMBG-3.0 背景移除、实验性 image-to-SVG

## 适用场景

- 在 Mac 上离线生成图片，不依赖云服务或账号
- 本机进行图像编辑、多参考图编辑与背景移除
- 8GB/16GB 内存 Mac 上通过 SSD 流式加载等模式运行大模型

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L27: **DiffusionBear** — a free macOS studio that runs **Ideogram 4.6 Q4 MLX**, SDXL (and its derivatives), FLUX.1, FLUX
> L29: It is built on Apple's MLX framework, so it is
> L18:  macOS, Apple Silicon only

## 星数曲线

```mermaid
xychart-beta
    title "OuincheWinch/DiffusionBear 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 26 --> 52
    line [28, 29, 30, 31, 33, 34, 39, 46, 48, 47, 48, 49, 50, 50]
```

2026-11-20 28 → 2026-12-19 50（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `8ce74a49597e` · [字段定义](../../DATASET.md)*
