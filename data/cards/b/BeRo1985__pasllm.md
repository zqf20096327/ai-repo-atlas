# BeRo1985/pasllm

⭐ 113 · Pascal · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/BeRo1985/pasllm) · 个人维护

**Pascal 原生本地 LLM/图像/音乐推理引擎，开发者本地运行模型**

以 Object Pascal 实现的本地推理引擎，无 Python 及外部依赖，覆盖语言模型推理、文生图/图像编辑与音乐生成。支持 Llama、Qwen、Phi、Gemma、Mixtral 等多种架构与自研 Q4*NL 等 4/8 位量化格式；可在 CPU、Vulkan 或 Metal 上运行，并支持将 transformer 层后缀放在 GPU 的混合放置。CLI 直接读取 Hugging Face SafeTensors 目录与 GGUF 文件（部分直接加载、部分转换缓存），提供 CLI 与 FMX/VCL/LCL 桌面 GUI，含工具调用、聊天记录与上下文自动压缩机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Object Pascal 实现，推理无 Python 与外部依赖
- CPU/Vulkan/Metal 三种后端，支持 GPU-CPU 层混合放置
- CLI 可直接读取 HF SafeTensors 目录与 GGUF，部分模型免转换加载
- 自研 Q40NL–Q43NL 4 位量化格式与文本/图像/音乐多模态生成

## 适用场景

- 在本地离线运行语言模型进行文本对话与工具调用
- 用 Pascal/Delphi 应用内嵌 LLM 推理能力
- 本地生成与编辑图像、生成音乐并分离音轨

## 场景标签

`推理引擎` `图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L7: A local inference engine for language models, music and image generation, written in Object Pascal.
> L11: PasLLM is a native Pascal implementation for running LLMs locally with optimized quantization and inference capabil
> L25: - **CLI and GUI** - Both command-line interface and visual applications (FMX, VCL, LCL)

## 星数曲线

```mermaid
xychart-beta
    title "BeRo1985/pasllm 星数(近 5 点)"
    x-axis ["2026-11-17", "2026-11-22", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 108 --> 114
    line [109, 110, 111, 113, 113]
```

2026-11-17 109 → 2026-12-16 113（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e5e1698a0f7a` · [字段定义](../../DATASET.md)*
