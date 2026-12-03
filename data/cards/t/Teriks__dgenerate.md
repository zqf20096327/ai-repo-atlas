# Teriks/dgenerate

⭐ 46 · Python · BSD-3-Clause · 推送 2026-12-02 · [GitHub](https://github.com/Teriks/dgenerate) · [官网](https://dgenerate.readthedocs.io) · 个人维护

**可脚本化的 Stable Diffusion 图像/视频生成命令行工具与库**

dgenerate 提供命令行与 Python 库两种形态，用于生成和编辑图像、生成完整视频片段（LTX、Wan、Hunyuan、Kandinsky、MiniMax、Motif 等）、以及对动态输入做逐帧 AI 处理。支持文生图/图生图/局部重绘/扩散放大、ControlNet、LoRA、提示词加权等，可通过量化与 GGUF/FP8 检查点在有限显存上运行大模型；内置 shell 语言脚本、REPL 控制台界面，以及由本地 Qwen 模型从自然语言生成配置的 assistant 子命令。提供各平台安装包与 GPU 硬性要求。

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

- 支持多模型家族的图像与整段视频生成（LTX、Wan、Hunyuan、Kandinsky、MiniMax 等）
- ControlNet、T2I/IP Adapter、LoRA、Textual Inversion，模型来自 HuggingFace 与 CivitAI
- 量化与预量化 GGUF/FP8 检查点以在有限硬件上运行大模型
- 内置 shell 脚本语言、REPL 控制台，本地 Qwen 模型生成配置脚本

## 适用场景

- 用提示词批量生成图像变体并脚本化管理参数组合
- 从提示词或首帧生成短视频，或对现有视频做逐帧转换与放大
- 在控制台界面中构建复杂生成工作流并预览输出

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L16: ``dgenerate`` is a scriptable command-line tool (and library) for generating and editing images, generating whole v
> L94: * **GPU**: NVIDIA with CUDA 12.6 or newer, AMD (ROCm 7.2 or 7.14 on Linux, or AMD's Windows wheel index), or Apple 
> L108:  dgenerate stable-diffusion-v1-5/stable-diffusion-v1-5 --prompts "a cute cat" --inference-steps 15 20 30

## 星数曲线

```mermaid
xychart-beta
    title "Teriks/dgenerate 星数(近 5 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-11-16", "2026-11-29", "2026-12-03"]
    y-axis "stars" 43 --> 47
    line [45, 44, 45, 46, 46]
```

2026-10-31 45 → 2026-12-03 46（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `d7eaa6e4dd07` · [字段定义](../../DATASET.md)*
