# Teriks/dgenerate

⭐ 47 · Python · BSD-3-Clause · 推送 2026-12-25 · [GitHub](https://github.com/Teriks/dgenerate) · [官网](https://dgenerate.readthedocs.io) · 个人维护

**给创作者/开发者的 Stable Diffusion 图像视频生成与编辑 CLI 工具**

可脚本化的命令行工具（兼 Python 库），覆盖文生图、图生图、局部重绘、扩散放大、ControlNet/IP-Adapter/LoRA 等编辑技术，并支持 LTX、Wan、Hunyuan Video 等模型的整段视频生成与逐帧视频处理。内置 shell 语言与 REPL、组合式批量参数、显存管理与量化推理（GGUF/FP8 等）。另提供 Console UI 图形界面，内置本地 Qwen 模型可将自然语言请求转写为配置脚本。支持 Windows/macOS/Linux 安装向导及多种手动安装方式，GPU 要求覆盖 NVIDIA/AMD/Intel/Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单条命令生成整段视频（LTX/Wan/Hunyuan/Kandinsky 等），含首末帧与角色动画模式
- 量化与推理优化支持在有限显存上运行大模型，并可写出 GGUF/FP8 量化文件
- 内置 shell 语言、REPL 与插件系统，支持组合式批量生成变体
- 本地 Qwen 模型驱动的配置生成助手（--sub-command assistant）

## 适用场景

- 用命令行批量生成数百张图像变体
- 从提示词或静帧生成短视频 mp4，或逐帧变换整段视频
- 通过 ControlNet/LoRA 做可控的图像编辑与放大
- 在 Console UI 中交互式搭建生成工作流

## 场景标签

`图像生成` `视频生成` `图像视频处理` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L16: ``dgenerate`` is a scriptable command-line tool (and library) for generating and editing images, generating whole v
> L28: * Text to image, image to image, inpainting, and diffusion-based upscaling with SD 1.5 / 2.x, SDXL, SD3 / SD3.5, St
> L94: * **GPU**: NVIDIA with CUDA 12.6 or newer, AMD (ROCm 7.2 or 7.14 on Linux, or AMD's Windows wheel index), Intel (XP

## 星数曲线

```mermaid
xychart-beta
    title "Teriks/dgenerate 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-18", "2026-12-26"]
    y-axis "stars" 44 --> 48
    line [45, 46, 47, 47]
```

2026-11-27 45 → 2026-12-26 47（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ad6724f989df` · [字段定义](../../DATASET.md)*
