# OuincheWinch/DiffusionBear

⭐ 50 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/OuincheWinch/DiffusionBear) · [官网](https://www.diffusionbear.com/) · 个人维护

**Apple Silicon Mac 本地 AI 图像生成工作室，离线运行多模型**

面向 macOS Apple Silicon 的本地图像生成应用，基于 MLX/Metal 框架，仅支持 Apple Silicon 且无 CUDA/CPU 路径。支持 SDXL 系、FLUX.1/2/3、Qwen-Image 2.1、Krea 2、Z-Image-Turbo 等多种模型，权重首次下载后完全离线运行，无需账号或云端。提供分层内存管理管线、FP16 计算、低内存 VAE 解码、8 GB Mac 的 SSD 流式加载等内存优化，并内置本地 REST API 与 MCP 服务器供 agent 调用。以 arm64 安装包分发，MIT 许可。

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

- 基于 Apple MLX/Metal，100% 本地离线生成，无账号无云端
- 支持 SDXL、FLUX.1/2/3、Qwen-Image、Krea 2、Z-Image-Turbo 等多引擎
- 分级内存管线、FP16、行条带 VAE 解码、8 GB Mac SSD 流式加载
- 内置本地 REST API 与 MCP server（11 工具），可由 agent 离线驱动

## 适用场景

- 在 Mac 上离线生成图像，不经云端
- 在 8-16 GB 内存的 Mac 上运行大模型图像生成
- 通过 MCP/REST API 让本地 agent 调用图像生成

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7:  v0.5.3 &nbsp;·&nbsp; a local-first image generation studio for Apple Silicon
> L17:  Built on MLX / Metal
> L30: It is built on Apple's MLX framework, so it is
> L31: **Apple Silicon only**. There is no CUDA or CPU path — MLX is macOS/Metal

## 星数曲线

```mermaid
xychart-beta
    title "OuincheWinch/DiffusionBear 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 26 --> 52
    line [28, 29, 30, 31, 33, 34, 39, 46, 48, 47, 48, 49, 50]
```

2026-11-19 28 → 2026-12-18 50（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `a3d437736db5` · [字段定义](../../DATASET.md)*
