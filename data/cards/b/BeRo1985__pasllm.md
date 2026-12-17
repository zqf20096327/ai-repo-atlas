# BeRo1985/pasllm

⭐ 113 · Pascal · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/BeRo1985/pasllm) · 个人维护

**Object Pascal 本地 LLM/图像/音乐生成推理引擎**

用纯 Object Pascal 实现的本地多模态推理框架，支持 Llama、Qwen、Phi、Gemma、Mixtral 等多种模型架构，含自研 Q4*NL 等 4/8 位量化格式。推理可运行于 CPU、Vulkan 计算设备或 Apple Metal GPU，并可把部分 transformer 层放在 GPU、其余在 CPU 分层执行。提供 CLI 与 FMX/VCL/LCL 桌面应用，支持 MCP 工具调用确认、上下文自动压缩与 GGUF/SafeTensors 直接读取或转换。无 Python 或外部推理依赖，需 Delphi ≥11.2 或 FreePascal ≥3.3.1 编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Object Pascal 实现，推理无 Python 或外部依赖
- 自研 Q40NL–Q43NL 等量化格式与 FP8/BF16 支持
- CPU、Vulkan、Metal 三种后端，支持 GPU/CPU 分层放置
- 支持图像生成（Z-Image、Qwen-Image、FLUX.3 等）与音乐生成模型

## 适用场景

- 在无 Python 环境下本地运行 LLM 对话与文本生成
- 用 Pascal/Delphi 应用集成语言、图像或音乐生成推理能力
- 读取 Hugging Face SafeTensors 目录或 GGUF 文件做本地推理与格式转换

## 场景标签

`推理引擎` `模型量化` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L11: PasLLM is a native Pascal implementation for running LLMs locally with optimized quantization and inference capabil
> L13: Inference runs on the CPU, on a Vulkan compute device, or on an Apple GPU through Metal. The graph planner can plac
> L25: - **CLI and GUI** - Both command-line interface and visual applications (FMX, VCL, LCL)

## 星数曲线

```mermaid
xychart-beta
    title "BeRo1985/pasllm 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-12-13", "2026-12-15", "2026-12-17"]
    y-axis "stars" 108 --> 114
    line [109, 110, 111, 113, 113]
```

2026-11-18 109 → 2026-12-17 113（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `70417c59163e` · [字段定义](../../DATASET.md)*
