# OuincheWinch/DiffusionBear

⭐ 54 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/OuincheWinch/DiffusionBear) · [官网](https://www.diffusionbear.com/) · 个人维护

**Apple Silicon Mac 本地离线 AI 图像生成工作室**

面向 Apple Silicon Mac 用户的本地图像生成应用，基于 Apple MLX 框架通过 Metal GPU 运行多款扩散模型（Ideogram 4.6、FLUX 系列、Qwen-Image、SDXL 及衍生、Krea 2、Z-Image-Turbo 等），权重一次下载后可完全离线使用，无账号、无云端调用、无按图计费。功能涵盖文生图、生成式填充、参考图编辑、LoRA、图层分解、背景移除与 SVG 矢量化。以 arm64 安装包分发，MIT 许可；仅支持 macOS Apple Silicon，无 CUDA 或 CPU 路径。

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

- 基于 MLX/Metal，仅支持 Apple Silicon，100% 本地运行、无账号无 token
- 支持多款图像模型：FLUX.1/2/3、SDXL、Qwen-Image 2.1 & Edit & Turbo、Krea 2、Z-Image-Turbo、Ideogram 4.6 Q4 MLX 等
- 生成式填充、参考图编辑、LoRA、图层分解、RMBG-3.0 背景移除、实验性 SVG 矢量化
- 提供 Agentic API（本地 API + /docs 文档，可选 LAN Bearer 认证）与 MCP/AI agents 能力

## 适用场景

- 在 Mac 上离线生成图像，不依赖云服务
- 带蒙版做局部重绘与对象移除
- 用参考图做多轮编辑与图层合成
- 通过本地 API 接入 agent 工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L18:  macOS, Apple Silicon only
> L27: **DiffusionBear** — a free macOS studio that runs **Ideogram 4.6 Q4 MLX**, SDXL (and its derivatives), FLUX.1, FLUX
> L29: It is built on Apple's MLX framework, so it is

## 星数曲线

```mermaid
xychart-beta
    title "OuincheWinch/DiffusionBear 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 29 --> 56
    line [31, 33, 34, 39, 46, 48, 47, 48, 49, 50, 53, 54, 54]
```

2026-11-27 31 → 2026-12-26 54（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `c99982cba023` · [字段定义](../../DATASET.md)*
