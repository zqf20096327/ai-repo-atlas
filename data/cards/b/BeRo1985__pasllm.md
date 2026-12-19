# BeRo1985/pasllm

⭐ 113 · Pascal · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/BeRo1985/pasllm) · 个人维护

**给本地用户的纯 Pascal 多模态模型推理引擎**

用 Object Pascal 编写的本地推理引擎，支持 Delphi ≥11.2 与 FreePascal ≥3.3.1，无需 Python 或外部依赖即可运行语言、图像生成与音乐生成模型。支持 CPU、Vulkan 与 Metal 后端，可在 GPU 与 CPU 间分层放置 transformer 层；提供自研 Q4*NL 等量化格式，并可读取 Hugging Face SafeTensors 目录与 GGUF 文件（直接或转换后缓存）。提供 CLI 与 FMX/VCL/LCL 桌面应用，支持 MCP 工具调用与确认机制。主仓库已迁移至 git.rosseaux.net，GitHub 为镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Object Pascal 实现，推理无 Python 与外部依赖
- CPU/Vulkan/Metal 三种后端，可分层混合放置模型到 GPU/CPU
- 直接读取 Hugging Face SafeTensors 与 GGUF，含转换缓存路径
- 支持 MCP 工具调用、逐次/全部确认策略与上下文自动摘要

## 适用场景

- 在没有 Python 环境的 Pascal/Delphi 工程中本地运行 LLM
- 在 CPU、Vulkan 或 Metal 设备上做文本、图像、音频输入的推理
- 本地生成图像（Z-Image/Qwen-Image/FLUX 等）与音乐（ACE-Step/YuE2 等）
- 配置 MCP 工具的聊天代理与调用确认流程

## 场景标签

`推理引擎` `图像生成` `多模态` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L7: A local inference engine for language models, music and image generation, written in Object Pascal.
> L11: PasLLM is a native Pascal implementation for running LLMs locally with optimized quantization and inference capabil
> L17: - **Pure Object Pascal** - No Python or external dependencies for inference

## 星数曲线

```mermaid
xychart-beta
    title "BeRo1985/pasllm 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-12-13", "2026-12-15", "2026-12-19"]
    y-axis "stars" 108 --> 114
    line [109, 110, 111, 113, 113]
```

2026-11-20 109 → 2026-12-19 113（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `01b0ed29d743` · [字段定义](../../DATASET.md)*
