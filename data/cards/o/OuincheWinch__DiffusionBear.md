# OuincheWinch/DiffusionBear

⭐ 50 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/OuincheWinch/DiffusionBear) · [官网](https://www.diffusionbear.com/) · 个人维护

**给 Mac 用户的本地 AI 图像生成工作室，完全离线运行**

面向 Apple Silicon Mac 的本地图像生成应用，以 arm64 安装包分发，MIT 许可，基于 Apple MLX 框架与 Metal GPU，无 CUDA 或 CPU 路径。支持 FLUX 系列、SDXL 及衍生物、Qwen-Image、Z-Image-Turbo、Krea 2、Bria FIBO 2.0 等多个模型的离线生成、参考图编辑、ControlNet 与背景移除；模型权重首次使用时下载，之后 100% 离线运行。内置分层内存生命周期管线以适配 8/16 GB 统一内存，并提供 REST API 与 MCP server 供外部 Agent 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Apple MLX/Metal，100% 本地运行，无需账号或云端调用
- 支持 FLUX/SDXL/Qwen-Image 等多模型的文生图、img2img、编辑与生成式填充
- 提供本地 REST API 与 MCP server（11 个工具），可被 Claude Desktop/Cursor/Cline 驱动
- 分层显存生命周期与 SSD 流式加载，支持 8 GB 内存 Mac

## 适用场景

- 在没有 GPU 服务器的情况下在 Mac 本地生成图片
- 离线批量出图，不想走按图计费或云服务
- 让本地 AI Agent 通过 MCP 工具调用图像生成
- 生成式填充与参考图编辑工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7:  v0.5.4 &nbsp;·&nbsp; a local-first image generation studio for Apple Silicon
> L25: 3. **Generate:** launch the app, pick a model in the **Models** tab (weights download once, then the app works 100%
> L27: **DiffusionBear** — a free macOS studio that runs **Ideogram 4.6 Q4 MLX**, SDXL (and its derivatives), FLUX.1, FLUX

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `f0081aec2198` · [字段定义](../../DATASET.md)*
