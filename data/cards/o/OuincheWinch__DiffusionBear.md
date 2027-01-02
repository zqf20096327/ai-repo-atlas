# OuincheWinch/DiffusionBear

⭐ 58 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/OuincheWinch/DiffusionBear) · [官网](https://www.diffusionbear.com/) · 个人维护

**Apple Silicon Mac 上的本地离线 AI 图像生成工作室**

面向 Apple Silicon Mac 用户的本地图像生成应用：基于 Apple MLX/Metal 框架，内置 28 个模型与工具（覆盖 15 个模型家族，含 FLUX、SDXL、Qwen-Image、Krea 2、Z-Image-Turbo、ERNIE-Image 等），支持文生图、参考图编辑、生成填充、图层分解、LoRA、SVG 矢量化与背景移除。模型权重首次下载后完全离线运行，无需账号或云服务。仅提供 macOS Apple Silicon 版本（zip 安装包），无 CUDA 或 CPU 路径。附带 Local API 文档与 MCP/AI agents 教程章节。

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

- 内置 28 个模型与工具，覆盖 15 个模型家族
- 基于 MLX/Metal，权重下载后 100% 离线运行，无需账号与云服务
- 支持生成填充、图层分解、LoRA、图生 SVG、背景移除等工具
- 提供 Local API 与 AI agents/MCP 支持，附 EP.00-EP.10 视频教程

## 适用场景

- 在 Mac 上离线生成图像，不依赖云服务
- 用参考图做多轮编辑与生成填充
- 本地批量测试不同开源图像模型的出图效果

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L17:  Built on MLX / Metal
> L27: **DiffusionBear** — a free macOS studio that runs **Ideogram 4.6 Q4 MLX**, SDXL (and its derivatives), FLUX.1, FLUX
> L30: **Apple Silicon only**. There is no CUDA or CPU path — MLX is macOS/Metal

## 星数曲线

```mermaid
xychart-beta
    title "OuincheWinch/DiffusionBear 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 32 --> 59
    line [34, 39, 46, 48, 47, 48, 49, 50, 53, 54, 56, 57, 57]
```

2026-12-03 34 → 2027-01-02 57（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 low · 依据 README sha `39f392c2a38b` · [字段定义](../../DATASET.md)*
