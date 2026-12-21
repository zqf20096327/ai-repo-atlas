# BeRo1985/pasllm

⭐ 113 · Pascal · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/BeRo1985/pasllm) · 个人维护

**用 Object Pascal 编写的本地 LLM/图像/音乐生成推理引擎**

PasLLM 是一个纯 Object Pascal 实现的本地推理引擎，覆盖语言模型推理、图像生成编辑与音乐生成，无需 Python 或外部推理依赖。推理可在 CPU、Vulkan 计算设备或 Apple Metal GPU 上运行，支持将 transformer 层后缀放置到 GPU 的分层分配。支持 Llama、Qwen、Phi、Gemma、Mixtral 等多架构，实现 Q40NL 等自定义 4/8-bit 量化格式，可读取 Hugging Face SafeTensors 目录与 GGUF 文件（部分直接加载、部分转换缓存），提供 CLI 与 FMX/VCL/LCL 桌面聊天界面，并包含 MCP 工具调用确认机制与上下文自动压缩选项。需兼容 Delphi ≥11.2 或 FreePascal ≥3.3.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Object Pascal 实现，无 Python 与外部推理依赖
- CPU、Vulkan、Metal 三种推理后端，支持 GPU/CPU 分层放置
- 自定义 Q4*NL 量化格式及 FP8/FP16/BF16 支持
- 图像生成（Z-Image/FLUX.3/Stable Diffusion 等）与音乐生成（ACE-Step/YuE2 等）多引擎

## 适用场景

- 在本机不依赖 Python 环境运行语言模型对话
- 用 Pascal/Delphi 应用集成 LLM、图像或音乐生成能力
- 在无专用 GPU 的机器上用 CPU 或 Vulkan 跑量化模型

## 场景标签

`推理引擎` `图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L11: PasLLM is a native Pascal implementation for running LLMs locally with optimized quantization and inference capabil
> L17: - **Pure Object Pascal** - No Python or external dependencies for inference
> L25: - **CLI and GUI** - Both command-line interface and visual applications (FMX, VCL, LCL)

## 星数曲线

```mermaid
xychart-beta
    title "BeRo1985/pasllm 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-13", "2026-12-15", "2026-12-21"]
    y-axis "stars" 109 --> 114
    line [110, 111, 113, 113]
```

2026-11-22 110 → 2026-12-21 113（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2074e0457112` · [字段定义](../../DATASET.md)*
